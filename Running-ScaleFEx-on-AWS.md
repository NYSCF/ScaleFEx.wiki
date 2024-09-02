## Should you use the cloud?

Image analysis is a compute intensive task and depending on your dataset can be very resource and time consuming. If you do not have the computing power necessary to deploy ScaleFEx on large datasets you should consider using cloud computing as an alternative.
AWS cloud services rent computing power on an 'on-demand' basis. You only pay for what you use which makes it cost efficient for such workflows.
With ScaleFEx on AWS, we built a beginner friendly approach, leveraging Infrastructure As A Service, that enables a performant and cost effective deployment.

## How to deploy?

Follow this technical documentation to deploy ScaleFEx on the AWS cloud. 

### **Step 1: Set Up IAM Policy and User Permissions**

This first step is for the administrator of the account to take care of. You will create an account with the necessary permissions to deploy ScaleFEx.
Use the admin account to log in to the AWS Management Console.

- Navigate to the IAM service. Go to **Users** > **Add user**. Enter a user name (e.g., `scalefex-user`). Creating a specific user with limited permissions follows the principle of least privilege, by restricting access to only what is necessary.
- Navigate to the IAM service. Go to **Policies** > **Create policy**. Copy and paste the content of the JSON file available in the Template folder of the repository
    
    Enter the following name for the policy (e.g., `CloudFormationS3ExecutionPolicy`) and create the policy.
    
- Go to **Users** > select the `scalefex` user > **Permissions** > **Add permissions**. Attach the `CloudFormationS3ExecutionPolicy`.

### **Step 2: Prepare and Execute CloudFormation Templates**

Now log out of AWS and log back into the AWS console as the newly created scalefex user. 

- Navigate to the **S3** service. Create a new bucket using the default configuration. For each new experiment, create a folder within the S3 bucket named after the experiment. Upload the data into the respective folders.


- Navigate to the **CloudFormation** service. Create a stack, upload the `infrastructure.yaml` file available [here](https://github.com/NYSCF/ScaleFEx/blob/main/AWS_CloudFormation_Templates/Infrastructure.yaml) and follow the prompts.
    Execute the cloudformation template. It will create the security infrastructure (VPC, Subnet, Security group) as well as an IAM instance profile that will allow you to compute ScaleFEx safely.
    
**Steps 1 and 2 are initialization steps that will only need to be followed once. They enable the ScaleFEx implementation to run.**

### **Step 3: Run ScaleFEx** 

This last step will be followed for each run to be computed. It will create and then delete the infrastructure specific to your run.

In the top right corner of the AWS console, make sure to switch to your region of choice.
First navigate to the AMI Catalog, and find the most recent AMI for the first product (Amazon Linux). I.E. 'ami-06c68f701d8090592'. Write it down for future use.

Create another cloudformation stack, upload the `scalefex_init.yaml` file available [here](https://github.com/NYSCF/ScaleFEx/blob/main/AWS_CloudFormation_Templates/ScaleFEx_init.yaml), fill-in the necessary based parameters. Refer to our documentation [here](https://github.com/NYSCF/ScaleFEx/wiki). If you want to save your parameters for future use, you can directly edit the Template after downloading it.

Make sure to follow the example provided as default parameters.

This will create a first EC2 instance that will execute some checks, launch the instances that will execute your computation in parallel, and monitor all these machines. With our default parameters these checks will take 5 to 10 minutes. Navigate to EC2 and make sure that the 'Init' instance you just created in running. If it is terminated, restart from Step 1. 

Your output will then be progressively accessible in the S3 bucket in the folder the user specified. Once the computation is over, the instances will terminate themselves. **Make sure that it is the case by going to the EC2 and checking that there are no Instances running.** You should then delete your images from the S3 bucket to maintain costs low.

For a better optimization, experimented users might want to use a different machine type and number of workers, theses two arguments work in pair and we recommend you use the based parameter unless necessary.
You can edit the instance-type argument, replace it with the machine type that fit best your use case.
Each worker computes one well in parallel, the base parameter has been set to 40 but you might want to change it for example if you are only computing a few wells.
You can find the number_of_worker argument in the ScaleFEx_init.yaml clouformation template. Simply search for  'n_of_workers: 40|' and change the number to fit best your use case. 
**Make sure to keep the number of workers below the number of vcpu of your machine type.**


## What happens?

Thanks to Infrastructure as code with the service Cloudformation, we are able to deploy several essential infrastructure on the cloud using a normalized code, a 'template'.
The user can input some parameters when deploying the template that then will be passed to the infrastructure.

The first template creates a Virtual Private Cloud (VPC) and several subnets as well as a security group.
It also creates an Instance profile that will be used by the different machines.

These will then be referenced in the second template that will instantiate a linux EC2-instance and run the AWS_scalefex_main.py python script. This script will compute the 'flat field correction', divide the dataset into subsets based on the number of subsets passed as argument and on the size of the total dataset. Then it deploys and monitors the N spot instances, machines that will execute the scalefex_extraction code and will extract the ScaleFEx features based on the parameters passed. 

The machines, after processing the data, will upload the results back to S3 and be terminated automatically. 
