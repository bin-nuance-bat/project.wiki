[TensorFlow](https://www.tensorflow.org/), as you may have heard, is an open source library for machine learning, originally developed by Google. However, you may not be familiar with TensorFlow.js - an implementation of some of the basic frameworks in JavaScript, designed to run in the browser as well as Node.js by taking advantage of WebGL to accelerate computations. Using this relatively new development in machine learning, we attempted to build a web app that applied some of it's features in order to recognise products sold in the office honesty store from a camera feed. Along the way, however, a few problems were encountered and discoveries made, so hopefully by compiling what we learned about the library, I can save you some time should you chose to use it in future.

## What's it good at?

There's a few neat examples of what the library is capable of on the [TensorFlow.js](https://js.tensorflow.org/) home page. You'll probably notice that these examples tend to either use entirely pre-trained models or perform very basic transfer-learning when running in the browser, though.

Playing around with the [Emoji Scavanger Hunt](https://emojiscavengerhunt.withgoogle.com/) demo is a great way to see the speedy predictions in action. The app flashes up an emoji and you are tasked with pointing your phone's camera at a real example of that object as quickly as possible. It's impressive how well it's able to pick up on some things and how quickly it identifies objects after they come into frame, despite the relatively low performance of many mobile devices. That said, it is evident they have compensated for this lack of performance by reducing accuracy and confidence levels. With some emjoi's in particular, such as the light-bulb, it is very easy to get a false positive.

The [PacMan](https://storage.googleapis.com/tfjs-examples/webcam-transfer-learning/dist/index.html) demo is also a lot of fun to play with. It uses transfer-learning ideas to re-train an existing model to recognise new classes. In this instance, the 4 directions which you would like to move PacMan in. You need only collect a few example images for each class, they recommend at least 30, for it to start working fairly well. I'd say if you go as far as 100 per class and chose your "triggers" well, you might get something quite enjoyable to play.

## What's it not so good at?

In the 2 demos discussed above, most of the grunt work is being done by an already trained model. This is a common theme across the other examples and demos. It is clear that TensorFlow have placed a focus these areas. The reason for doing so became ever more apparent as we attempted to delve into model training for our project. We wanted a model that could recognise new classes of items from a webcam feed in the browser, much like the PacMan demo. The difference being, we wanted our model to recognise around 50 different products, not just 4 directions. This meant that we needed much more training data. Even only using around 30 images for each class, we would still need around 1500 training images to achieve any kind of reliability in our model. Moreover, the regular TensorFlow library examples of transfer learning recommend a minimum of 100 training images for each class!

But why is this a problem? Well, when running TensorFlow as a dedicated application on your machine, file system access and RAM usage are much more in your control, allowing you to easily manage large training sets. However, in the browser we are not afforded this luxury. Instead, at least in the examples written by TensorFlow, we are simply loading all of our training data into memory immediately and passing the whole lot as one giant tensor to the model for training. Once you start to collect more than a few hundred training images, you might start to see problems occurring. Most of which manifested themselves as crashes.

You might intuitively think that this is easily avoided by simply training the model on only a small subset of the training data at a time. Then, returning to the model with a new set of data and repeating the process but it turned out to not be so simple. Instead we found that by not providing it with enough examples of each class on the first run, over-fitting was completely unavoidable.

## How can we mitigate these problems?

After much trial and error, many hours spent collecting training images, 2 different target devices and hundreds of failed models, these are my best tips for using TensorFlow.js in the browser.

### Know your target hardware

TensorFlow js is obviously targeted at low-power, low-performance mobile devices. Particularly when used in conjunction with MobileNet, for example, a model designed specifically with mobile device performance in mind. However, this does not mean it is capable of running on any old device. Initially we targeted our project at a low cost android tablet, the Kindle Fire HD 8, but quickly discovered that such devices have very limited WebGL capabilities. While they do technically support WebGL in the browser, support is limited and it was impossible to run any models on the device as necessary features of WebGL simply weren't implemented as a performance boosting measure on these low-end devices. Therefore, we decided to target an iPad Air 2 instead and found the performance on this device to be much more reasonable. Obviously, there is a large price gap between these two devices, but it was what we had available. If you're hoping to nab a cheaper device, I'd recommend you try-before-you-buy if you're able to. Maybe pop in to the local store and see if you can load up [WebGL Report](http://webglreport.com/) on a demo model to see what features are supported. Look out for `EXT_color_buffer_float` in particular as I found this to be a good indicator of whether the device is supported.

### Know your target software

Moreover, when it came to the training process we noticed a distinct difference in success between Windows and Mac OS and even differences between individual browsers. It turns out that Mac's are much better at in-browser training than PC's. Mac's have great support for OpenGL out of the box while Windows does not. Therefore, browsers like Chrome and FireFox use [ANGLE](https://en.wikipedia.org/wiki/ANGLE_(software)) to translate OpenGL API calls to Direct3D which is better supported on Windows. This could explain some of the performance loss. While using our model training app, I was able to load in maybe 400-500 training images in Chrome on windows, a couple hundred more in Firefox and almost none in Edge before the browser either crashed or disposed of it's WebGL context for consuming too much memory. But, on Mac OS, we could easily load up 1000+ training images and while performance wasn't by any means ideal, it did work.

### Consider how many classes you need

If you're hoping to train a model to recognise more than just a few classes, then it's pretty likely that you're going to struggle in-browser. As previously mentioned, we wanted a model that could recognise around 50 different products from a shop - with the possibility to expand on this in future - but we had very little success with this. We were able to train a pretty good model using only 4 products, though. Therefore, if your use case only requires a small number of classes, you'll probably do alright but anything higher than single digits is probably a no-go. As such, it may be that you end up in a similar situation to ourselves, training the model using the regular TensorFlow library outside of the browser and exporting this to a web-friendly format for later use.

### Experiment with confidence metrics

Initially we simply decided that having a "threshold" - a value where if the model predicted a particular class with a certainty of at least that amount, we could be confident it was correct - would be sufficient. However, the more classes you add, the lower this threshold has to become as the model would spread it's bets across more classes. Instead we settled on using 2 metrics to determine confidence. Firstly, as we were continuously predicting from a video feed, we would ensure that the last `N` top predictions were for the same class, where we found 3 to be a good value here. And secondly, we ensured the top prediction had a value some percentage higher than the second best prediction and found 20% to be a good figure in this instance.

### Use the right base model

In transfer-learning we are using an already trained model and re-purposing it for our own use. This is done by "chopping off" the last few layers of a model and training a new, smaller model to replace these few layers - taking the last layer used from the original model as an "activation" to act as our inputs to the new model. As such, you have a choice of which model to use for generating these activations. The MobileNet collection of models is an excellent place to start for image-retraining on mobile devices but there are several versions listed on [TensorFlow Hub](https://www.tensorflow.org/hub/modules/image). These models have a multiplier which ranges from 25-100%. By choosing a lower multiplier, the model detects fewer features, but the activations produced are also smaller which can be a big benefit to us when memory resources are so limited. In the end we settled on the 224x224, 25% model trained on images 224 pixels in size and compressed to 25% of their original size.

### Collect good training data

Collecting the training data needed to build your model can be a *very* tedious process but it is one of the most important factors in making a good model. Our initial training data consisted of myself holding the products in front of a camera in different orientations and angles against a plain but consistent-across-all-classes background. The resulting model was quite good at predicting some products, but others it was plain hopeless at and we could only pull the wool over the clients eyes for so long by cherry picking which products were used in the demos! So, here's my checklist for collecting good training data:

- **Collect true-to-life data**

  By taking images in the same location as what our model would see, we ensured that the background, lighting, and positioning of objects was more true to life and we saw vastly better results. Furthermore, as we knew our model would always be seeing images through the iPad's camera, we collected all the training images using the very same device and camera.


- **Don't use repetitive data**

  The more images you have in a class that are too similar to each other, the more likely the model will find something in those images to over-fit to. If 2 images in our training set looked too alike, 1 of them got the axe. This made it much better at picking up on the details we wanted it to, ones related to the object of interest. Towards the end of our project we had a stream-lined process whereby each member of the team would take a few photos of each product each day. This meant the person holding the product, their clothing, the time of day and as such lighting conditions, and the way in which a product was held were all varied a great deal across all of our training data.

- **Make use of an "unknown" class**

  By training the model with an additional class, simply called "unknown", which consisted of a whole array of random images the model might see that didn't represent a product, it was much easier to tell when the model had confidently recognised something. If someone simply didn't put a product in front of the camera then the model would tend to sway towards this class for it's prediction allowing us to be more confident when we did get a real prediction.

## To summarise

So, bringing this all together, we found that while TensorFlow.js is great for running in-browser predictions and even for re-training models on small datasets. However, should you wish to have a model trained on more than a few classes or with a dataset larger than a few hundred examples, you're probably best sticking to regular old TensorFlow. Moreover, not all low-end hardware supports the WebGL features needed to perform such tasks and you may have to bring this into consideration.

Lastly, once you start building your models, it's important to carefully think through how to curate your training data as well as considering the best ways to interact with your model; both in terms of it's inputs and how you generate activations, and how you react to it's predictions.