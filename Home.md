Welcome to the AR-VR-Experience-for-Beauty-Products wiki!

MINISTRY/ORGANIZATION NAME : Hindustan Unilever Ltd

IDEA/ SOLUTION/ PROTOTYPE
We are using AR-Core to create the app to simulate reality. The idea is to create QR codes of different beauty product (we need the products detail from UNL). User will scan the QR code or the image and after that the app will process and align with your face and will display the product effect on you for e.g.  Different lipstick shades on your lips as per QR code. Products can be sorted by ingredients for e.g. coco or shca for allergic reactions (natural, chemical based), pigments used etc.
It’s not just a 3D view, user can view all the ingredients, price and all the product related information. We will have some soft buttons so that app can suggest you best shades that are just made with accordance with your skin shade.

 We are connecting this app with firebase so that we can upload new data from HUL without updating the app (EVERYTHING IS IN REAL TIME). We can send push notification to the users to keep them updated.

					

HOW IT WORKS?
We are using Blender (a 3D modelling open source software) to create 3D/Real textures/effects of products, after creating the models in Blender we are exporting the model in .obj format with .mtl file(for materials and textures). Now, using Android studio we will import the model and material files using sceneform plugin inside the sample data folder and will add the assets block to our gradle file to sync it again.
	Now, to show the face in the app in a 3D view we will be using ARFragment provided by ArCore, we will create an anchor and a parent node to attach the product effect to the mobile screen. We are using a function setOnTapArPlaneListener to listen the touch events on the ARFragment and do the required actions like zooming, rotate it, to see a exploded view and much more.
	We are using firebase realtime database to store other details like price, ingredients etc. We will use computer vision and haar cascade. Why we are using firebase database?
Firebase provides a realtime database which means if there is some price drop in the product then we can change the price accordingly in realtime(within seconds) and display the new price to the users using a push notification without the need to update the app. 



TECHNOLOGY STACK
ANDROID STUDIO – JAVA, XML
BLENDER
FIREBASE, npm, nodejs
ARCORE AND SCENEFORM

USE CASE
Augmented Reality based beauty experience so that you can feel it before buying the product. This can largely be used in retail shops as well as in for the online marketplace also. It can detect your skin shade and give you suggestions based on skin shades and preferences or filters set by user.

![](https://firebasestorage.googleapis.com/v0/b/fir-2-83e2c.appspot.com/o/Untitled-3.png?alt=media&token=9ba70b57-c79c-4b30-9687-b662c2e63297)





DEPENDENCIES / STOPPER
1. We need an ARCORE compatible device running android 7.1 or iOS.
2. Device should have an internet connection.
4. Sometimes if hardware is not of optimum quality results can be satisfying.







