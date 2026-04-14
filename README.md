# django-devops
Python django app devopsified. 

This is simple python django app deployed on docker hub.
 Steps to tun the app:
  1. "docker pull jasmeet181994/django-app:v1".
  2. App runs on port 8000.
  3. After pulling the image run : "docker run -d -p 8001:8000 jasmeet181994/django-app:v1".
  4. To access the app curl localhost:8001 (or any available port on your ,here 8001) or  go to your browser paste http://localhost:8001.
  5. Create AWS EKS cluster then deploy the app using deployment and LoadBalancer service.
  6. EKS will create load Balancer , the app can be accessed using DNS of load balancer.
