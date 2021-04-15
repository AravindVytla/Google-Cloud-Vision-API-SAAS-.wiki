Welcome to the Google-Cloud-Vision-API-SAAS- wiki!





# Exercise Google-Cloud-Vision-API-SAAS

The application requires users to upload an image, after uploading the image is sent to _Google Cloud Vision API_ which detects and classify multiple objects within the image as labels.

## Table of Contents
1. [Create Java Maven Project](#1-create-java-maven-project) 
	
2. [Configuration Set up in Google Cloud Console](#2-configuration-set-up-in-google-cloud-console)

3. [Create Application Access Page and its corresponding servlets](#3-create-application-access-page-and-its-corresponding-servlets)
2.visionapi.png

<br>

## 1. Create Java Maven Project

Create a Maven Java project in eclipse. Add the necessary dependencies in the <i>pom.xml</i>.<br>
google-cloud-vision - artifact is necessary for detecting labels.

## 2. Configuration Set up in Google Cloud Console
#### 1. Create a new project. <br>
![Project Creation](https://user-images.githubusercontent.com/41795172/114835273-40024080-9d86-11eb-9f4c-16dd9d7a8a51.png) <br>
#### 2. Enable Vision API. <br>
![Screen Shot 2020-11-09 at 5.25.49 PM.png](https://user-images.githubusercontent.com/41795172/114835227-337de800-9d86-11eb-84bb-57365b373009.png)<br>
#### 3. Grant Service account to access the project.
![Screen Shot 2020-11-09 at 5.26.58 PM.png](https://user-images.githubusercontent.com/41795172/114835244-38429c00-9d86-11eb-906c-9e64a4aff7f2.png) <br>
#### 4. Authenticating with Service account.
4 authentication.png
![Screen Shot 2020-11-09 at 5.27.22 PM.png](https://user-images.githubusercontent.com/41795172/114835253-3aa4f600-9d86-11eb-9976-d2124f331d34.png) <br>
#### 5. Verify the Service Account status.

![Screen Shot 2020-11-09 at 5.27.42 PM.png](https://user-images.githubusercontent.com/41795172/114835261-3c6eb980-9d86-11eb-85c0-e1f84a8b97dc.png) <br>
#### 6. create a key to request the vision api from your application.
![Screen Shot 2020-11-09 at 5.27.56 PM.png](https://user-images.githubusercontent.com/41795172/114835264-3e387d00-9d86-11eb-8a2d-b978d88f534c.png) <br>

## 3. Create Application Access Page and its corresponding servlets
 <b>Home.jsp</b> - Allows you to upload an image.<br>
 <b>Upload.java</b> - It's a servlet which recieves the request. Upon receiving the request, the image is converts as blobbytes and is processed in the method getImageLabels() to fetch its labels using the google cloud vision api. The fetched results are redirected to the view - Labels.jsp<br>
 ![Screen Shot 2020-11-09 at 8.20.22 PM.png](https://github.com/rojabalakrishnan/ExerciseSaas-LabelDetection/blob/main/Images/Screen%20Shot%202020-11-09%20at%208.20.22%20PM.png) <br>
 <b>Labels.jsp</b> - Returns the view of the image with its corresponding labels   
 ![Screen Shot 2020-11-09 at 8.20.56 PM.png](https://github.com/rojabalakrishnan/ExerciseSaas-LabelDetection/blob/main/Images/Screen%20Shot%202020-11-09%20at%208.20.56%20PM.png) <br>

## Deployed to GAE:
The following screenshots show how the application has been deployed to the Google App Engine.
1) Right-click on the project in Eclipse IDE and select 'Deploy to App Engine Standard'
![Screen Shot 2021-04-14 at 7 20 08 PM](https://user-images.githubusercontent.com/41795172/114840383-9b82fd00-9d8b-11eb-9609-38ceed8bb808.jpeg)

2) Select the project that has been created for label extraction which you already created one to enable Vision API in Google Cloud Platform.

![Screen Shot 2021-04-14 at 7 20 17 PM](https://user-images.githubusercontent.com/41795172/114840430-a8075580-9d8b-11eb-8f97-4e05743196bb.jpeg)

3) Once the deployment is success, the Eclipse IDE console states: 'Deployed service [default] to: {URL}' which will be our URL.

![Screen Shot 2021-04-14 at 7 19 22 PM](https://user-images.githubusercontent.com/41795172/114840499-b81f3500-9d8b-11eb-9751-086bbb0aa71b.jpeg)


