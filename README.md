Deploying a Static Website on AWS S3

As an introduction to AWS cloud services, I successfully deployed a static website using an S3 bucket. First, I signed up for the AWS Management Console and navigated to S3 to create a new bucket. During bucket creation, I enabled ACL (Access Control List) to allow appropriate permissions.

After the bucket was created, I uploaded the HTML file shared in class to the bucket. Once uploaded, I selected the file and used the “Make Public using ACL” option to ensure the object could be accessed publicly.

Next, I configured the bucket for static website hosting. By clicking on the bucket name, then navigating to Properties, I enabled Static Website Hosting and specified index.html as the index document. After saving these settings, the AWS S3 console generated a website endpoint URL at the bottom of the page, which I can use to access the deployed website.

This process allowed me to successfully host a static website on AWS S3, providing hands-on experience with cloud storage, access management, and website deployment.