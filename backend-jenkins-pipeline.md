```
properties(
    [
        parameters(
            [
                string(defaultValue: 'master', name: 'branch_name', trim: true),
                string(defaultValue: 'cs-agent-svc', name: 'app_name', trim: true),
                string(defaultValue: 'dev-cs', name: 'secret', trim: true),
                string(defaultValue: 'arn:aws:secretsmanager:ap-southeast-1:073584385202:secret:dev-cs-e8nNzk', name: 'SECRET_ARN', trim: true)
            ]
        ),
        buildDiscarder(
            logRotator(
                artifactDaysToKeepStr: '',
                artifactNumToKeepStr: '',
                daysToKeepStr: '',
                numToKeepStr: '2'
            )
        ),
        disableConcurrentBuilds(
//            abortPrevious: true
        ), 
        disableResume()        
    ]
)

podTemplate(
    containers: [
        containerTemplate(
            name: 'docker-builder',
            image: 'docker:20.10',
            ttyEnabled: true,
            command: 'cat',
        ),
        containerTemplate(
            name: 'awscli',
            image: 'amazon/aws-cli',
            ttyEnabled: true,
            command: 'cat'
        ),
        containerTemplate(
            name: 'k8s-deploy',
            image: '073584385202.dkr.ecr.ap-southeast-1.amazonaws.com/ops:version1',
            ttyEnabled: true,
            command: 'cat'
        ),
    ],
    // serviceAccount on EKS cluster
    serviceAccount: 'jenkins-deploy-sa',
    volumes: [
        hostPathVolume(hostPath: '/usr/bin/docker', mountPath: '/usr/bin/docker'),
        hostPathVolume(hostPath: '/var/run/docker.sock', mountPath: '/var/run/docker.sock')
    ]
)

{
    node(POD_LABEL) {
        stage('Init params') {
            script {
                GIT_REPOSITORY = "https://git-codecommit.ap-southeast-1.amazonaws.com/v1/repos/${app_name}"    
                dockerfile_dir = "./"
                repo_region = 'ap-southeast-1'
                repo_account_id = "073584385202"
                aws_ecr_region = 'ap-southeast-1'
                target_eks_namespace = "${app_name}"
            }
        }
        stage('Pull Code') {
            echo "1.Clone Repo Stage"
            git branch: '${branch_name}', credentialsId: '33c21032-1d4d-4726-83da-b7610f7e5695', url: "${GIT_REPOSITORY}" 
            script {
                build_tag = "${branch_name}" + sh(returnStdout: true, script: 'git rev-parse --short=8 HEAD').trim()
            }
            sh "echo build_tag is ${build_tag}"
        }
        stage('Build Project') {
            echo "2.Build Docker Image Stage"
            repo_uri = "${repo_account_id}.dkr.ecr.${repo_region}.amazonaws.com"
            container('docker-builder') {
                stage('Build Docker Image') {
                    withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',credentialsId: "e306ebbd-cd21-4169-b352-b46a656edb24",accessKeyVariable: 'AWS_ACCESS_KEY_ID',secretKeyVariable: 'AWS_SECRET_ACCESS_KEY']]) {
                        sh "cd ${dockerfile_dir} && docker build --build-arg AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID} --build-arg AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY} -t ${repo_uri}/${app_name}:latest ."
                        sh "docker tag ${repo_uri}/${app_name}:latest ${repo_uri}/${app_name}:${build_tag}"
                        sh "docker tag ${repo_uri}/${app_name}:latest ${repo_uri}/${app_name}:latest"
                    }
                }
            }
            container('awscli') {
                stage('Push Docker Image to ECR') {
                    withAWS(credentials:'e306ebbd-cd21-4169-b352-b46a656edb24') {
                        sh "docker login -u AWS -p \$(aws ecr get-login-password --region ${aws_ecr_region}) https://${repo_uri}"
                        try {
                            sh "aws ecr describe-repositories --repository-name ${app_name}"
                        } catch (err) {
                            echo err.getMessage()
                            sh "aws ecr create-repository --repository-name ${app_name}"
                            }
                        sh "docker push ${repo_uri}/${app_name}:${build_tag}"
                        sh "docker push ${repo_uri}/${app_name}:latest"
                    }
                }
            }
        }

        stage('Deployment') {
           echo "Start to deploy"
           container('awscli') {
                stage('kubeconfig produce') {
                    sh "aws eks update-kubeconfig --region ${repo_region} --name testDev --role-arn arn:aws:iam::073584385202:role/eksctl-testDev-jenkins-deploy-role"
                }
            }
           container('k8s-deploy') {
               stage('Update EKS deployment img ver') {
                       script {
                       def yamlFile = """
                            apiVersion: secrets-store.csi.x-k8s.io/v1
                            kind: SecretProviderClass
                            metadata:
                              name: ${app_name}-development-aws-secrets
                              namespace: ${app_name}
                            spec:
                              provider: aws
                              parameters:
                                objects: |
                                    - objectName: "${secret}"
                                      objectType: "secretsmanager"
                            """
                        writeFile file: 'secret-provider-class.yaml', text: yamlFile
                    }

                       try {
                            sh "kubectl describe ns ${app_name}"
                       } catch (err) {
                            echo err.getMessage()
                            sh "kubectl create ns ${app_name}"
                            }
  
                       try {
                            sh "kubectl describe  SecretProviderClass -n ${app_name} ${app_name}-development-aws-secrets"
                       } catch (err) {
                            echo err.getMessage()
                            sh "kubectl apply -f secret-provider-class.yaml"
                            }
                                
                       try {
                            sh "kubectl describe deployment ${app_name} -n ${app_name}"
                            sh "kubectl set image deployment/${app_name} ${app_name}=${repo_uri}/${app_name}:${build_tag} -n ${app_name}"
                            sh "kubectl delete pods -l app=${app_name} -n ${app_name}"
                       } catch (err) {
                            echo err.getMessage()
                            script {
                                def deployment = """
                                    apiVersion: apps/v1
                                    kind: Deployment
                                    metadata:
                                      name: ${app_name}
                                      namespace: ${app_name}
                                      labels:
                                        app: ${app_name}
                                    spec:
                                      replicas: 1
                                      selector:
                                        matchLabels:
                                          app: ${app_name}
                                      template:
                                        metadata:
                                          labels:
                                            app: ${app_name}
                                        spec:
                                          volumes:
                                            - name: secrets-store-inline
                                              csi:
                                                driver: secrets-store.csi.k8s.io
                                                readOnly: true
                                                volumeAttributes:
                                                  secretProviderClass: ${app_name}-development-aws-secrets
                                          containers:
                                            - name: ${app_name}
                                              image: >-
                                                073584385202.dkr.ecr.ap-southeast-1.amazonaws.com/${app_name}:${build_tag}
                                              ports:
                                                - name: grpc
                                                  containerPort: 9200
                                                  protocol: TCP
                                                - name: http
                                                  containerPort: 8000
                                                  protocol: TCP
                                              env:
                                                - name: PATH_TO_SECRET_FILE
                                                  value: /mnt/secrets-store/${secret}
                                              resources: {}
                                              volumeMounts:
                                                - name: secrets-store-inline
                                                  readOnly: true
                                                  mountPath: /mnt/secrets-store
                                              livenessProbe:
                                                httpGet:
                                                  path: /
                                                  port: 8000
                                                  scheme: HTTP
                                                initialDelaySeconds: 3
                                                timeoutSeconds: 1
                                                periodSeconds: 10
                                                successThreshold: 1
                                                failureThreshold: 3
                                              terminationMessagePath: /dev/termination-log
                                              terminationMessagePolicy: File
                                              imagePullPolicy: IfNotPresent
                                          restartPolicy: Always
                                          terminationGracePeriodSeconds: 30
                                          dnsPolicy: ClusterFirst
                                          serviceAccountName: ${app_name}-sa
                                          serviceAccount: ${app_name}-sa
                                          securityContext: {}
                                          schedulerName: default-scheduler
                                      strategy:
                                        type: RollingUpdate
                                        rollingUpdate:
                                          maxUnavailable: 25%
                                          maxSurge: 25%
                                      revisionHistoryLimit: 10
                                      progressDeadlineSeconds: 600

                                    """
                                    writeFile file: 'deployment.yaml', text: deployment
    

                                    def trustPolicyDocument = """{
                                    "Version": "2012-10-17",
                                    "Statement": [
                                        {
                                            "Effect": "Allow",
                                            "Principal": {
                                                "Federated": "arn:aws:iam::073584385202:oidc-provider/oidc.eks.ap-southeast-1.amazonaws.com/id/423C5DF6DEDDF9BDD824B9969D597079"
                                            },
                                            "Action": "sts:AssumeRoleWithWebIdentity",
                                            "Condition": {
                                                "StringEquals": {
                                                    "oidc.eks.ap-southeast-1.amazonaws.com/id/423C5DF6DEDDF9BDD824B9969D597079:aud": "sts.amazonaws.com",
                                                    "oidc.eks.ap-southeast-1.amazonaws.com/id/423C5DF6DEDDF9BDD824B9969D597079:sub": "system:serviceaccount:${app_name}:${app_name}-sa"
                                                }
                                            }
                                        }]
                                    }"""
                                    
                                    def service = """
                                        apiVersion: v1
                                        kind: Service
                                        metadata:
                                          name: ${app_name}
                                          namespace: ${app_name}
                                          labels:
                                            app: ${app_name}
                                        spec:
                                          ports:
                                            - name: ${app_name}-http
                                              port: 8000
                                              targetPort: 8000
                                              protocol: TCP
                                            - name: ${app_name}-grpc
                                              port: 9200
                                              targetPort: 9200
                                              protocol: TCP
                                          selector:
                                            app: ${app_name}
                                          type: ClusterIP
                                          """
                                          writeFile file: 'service.yaml', text: service

                                    
                                    def permissionsPolicyDocument = """{
                                        "Version": "2012-10-17",
                                        "Statement": [
                                            {
                                                "Effect": "Allow",
                                                "Action": ["secretsmanager:GetSecretValue", "secretsmanager:DescribeSecret"],
                                                "Resource": ["'"$SECRET_ARN"'"]
                                            }
                                        ]
                                    }"""
                                
                                    sh "aws iam create-role --role-name eks-testDev-addon-${app_name}-sa  --assume-role-policy-document '${trustPolicyDocument}'"
                                    sh "aws iam put-role-policy --role-name eks-testDev-addon-${app_name}-sa --policy-name SecretsManagerAccess --policy-document '${permissionsPolicyDocument}'"
                            }   
                            script {
                                def role_arn = sh(
                                script: "aws iam get-role --role-name eks-testDev-addon-${app_name}-sa --query 'Role.Arn' --output text",
                                returnStdout: true).trim()        
                                def serviceAccount="""
                                    apiVersion: v1
                                    kind: ServiceAccount
                                    metadata:
                                      name: ${app_name}-sa
                                      namespace: ${app_name}
                                      labels:
                                        app.kubernetes.io/managed-by: eksctl
                                      annotations:
                                        eks.amazonaws.com/role-arn: ${role_arn}
                                    """
                                    writeFile file: 'serviceAccount.yaml', text: serviceAccount
                            }
                            sh "kubectl apply -f serviceAccount.yaml"
                            sh "kubectl apply -f deployment.yaml"
                            sh "kubectl apply -f service.yaml"  
                       }
                    }
                }
            }
        stage('Finish') {
            echo "build_tag: ${build_tag}"
        }
    }
}
```