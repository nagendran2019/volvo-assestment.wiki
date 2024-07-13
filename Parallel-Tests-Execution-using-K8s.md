Running Test cases in parallel, below command can help in creating jobs to run tests in parallel. Will use manifests files of various feature test jobs (uploaded in same repo for reference) to create k8sjobs. Will be using k8s parallel processing approach. Command is below-

     **kubectl create -f ./jobs**

     NOTE- jobs is a folder which will have feature tests manifests yaml files as  given in below screenshot.

Reference documentation- https://kubernetes.io/docs/tasks/job/parallel-processing-expansion/ .

<img width="643" alt="image" src="https://github.com/user-attachments/assets/9413f8e4-488f-4063-9229-ff4ab07d263a"> .