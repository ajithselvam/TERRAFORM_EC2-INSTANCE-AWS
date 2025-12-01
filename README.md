# TERRAFORM_EC2-INSTANCE-AWS
TERRAFORM_EC2-INSTANCE-AWS
8GB RAM: t3.large instance type (2 vCPUs, 8GB RAM)
Ubuntu Latest: Automatically fetches the latest Ubuntu 22.04 LTS AMI
40GB SSD: GP3 SSD storage (better performance than GP2)

📋 Before Running:
1. Create a Key Pair (for SSH access):
bashaws ec2 create-key-pair --key-name my-key-pair --query 'KeyMaterial' --output text > my-key-pair.pem
chmod 400 my-key-pair.pem
2. Configure AWS Credentials:
bashaws configure
# Enter your AWS Access Key ID
# Enter your AWS Secret Access Key
# Enter default region (e.g., us-east-1)
3. Initialize Terraform:
bashterraform init
4. Review the Plan:
bashterraform plan
5. Apply the Configuration:
bashterraform apply
6. Connect to Your Instance:
bashssh -i my-key-pair.pem ubuntu@<public_ip>
🔧 Customization Options:
Change Region: Edit line 12
hclregion = "ap-south-1"  # Mumbai region
Different Instance Type (if you need more/less resources):

t3.medium - 4GB RAM
t3.xlarge - 16GB RAM
t3.2xlarge - 32GB RAM

Restrict SSH Access (recommended for security):
hclcidr_blocks = ["YOUR_IP/32"]  # Replace YOUR_IP with your actual IP
📊 What Gets Created:

✅ EC2 Instance (Ubuntu 22.04 LTS, t3.large)
✅ 40GB GP3 SSD storage
✅ Security Group (SSH, HTTP, HTTPS access)
✅ Elastic IP (static public IP)
✅ Encrypted storage

🧹 To Destroy Everything:
bashterraform destroy
