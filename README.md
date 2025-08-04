# anton-basic-eks-updated
add this to your README file:

run this command before apply to get the helm repo:

helm repo add aws-ebs-csi-driver [https://kubernetes-sigs.github.io/aws-ebs-csi-driver/](https://kubernetes-sigs.github.io/aws-ebs-csi-driver/)

helm repo update

If there is a syntax issue shown in vscode for 11b-storage-helm.tf, do terraform validate first. The linter may be out of date, but the syntax is valid