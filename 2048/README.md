# 2048 on AWS EKS

A simple demo deploying the popular 2048 game onto Amazon EKS.

### What’s Happening Here

1. **Launch EKS Cluster** — Uses `eksctl` to create a Kubernetes cluster, often with Fargate for serverless compute.
2. **Configure Networking & IAM** — Sets up OIDC provider, IAM roles & policies for the AWS Load Balancer Controller.
3. **Install Load Balancer Controller** — Uses Helm to deploy the AWS ALB Controller to handle Kubernetes Ingress.
4. **Deploy the 2048 Game** — Applies the Kubernetes YAML manifest to deploy the game and expose it via an Application Load Balancer.
5. **Access the Game** — You get a public ALB URL to open the 2048 game in your browser.
6. **Clean Up** — Remove the cluster and all AWS resources when done to avoid charges.

###  Credits

This project is based on the awesome Day 22 "2048 on EKS" demo from the **aws-devops-zero-to-hero** series by *Abhishek Veeramalla*.

Original repo: [aws-devops-zero-to-hero (Day 22)](https://github.com/iam-veeramalla/aws-devops-zero-to-hero/tree/main/day-22)
yt- https://youtu.be/RRCrY12VY_s?si=9xWEfiL9vJeQ7aLG
