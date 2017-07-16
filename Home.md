<body>
  <h1>Using Keras CNN to clone driving behavior
  </h1>
  <div class="entry">
<p></p>
 
<p>This is a convolution neural network with data augmentation that can successfully clone the behavior of a car to drive around a track. With the used of this model the car in the simulation can be driven autonomously around the track by executing python drive.py. The model was tested by running it through the simulator and ensuring that the vehicle could stay on the track.
</p>

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/drbm7OHORUE/0.jpg)](https://www.youtube.com/watch?v=drbm7OHORUE)

<h2 id="Dataset">Dataset</h2>
<p> 
The data set consists of image data and steering angles to train a neural network and then uses this model to drive the car autonomously around the track. Training data was chosen to keep the vehicle driving on the road. I used a combination of center lane driving, recovering from the left and right sides of the road. The training data used to train this model was a combined set of the couple recorded successful driving laps and other datasets that emphasized handling the sharp curves. Data was split 20% for validation and 80% for training.  
</p>

<ul>
<li>To exclude the features that are invariant for the training model, the images have been cropped to limit the view to the road</li>
</ul>
<table>
  <tbody>    
    <tr>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/kDUWgQ/image03.png" alt="image03" border="0"></a>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/mARivk/image00.png" alt="image00" border="0"></a>
    </tr>
  </tbody>
</table>
<h2 id="data-augmentation">Data augmentation</h2>
<p> 
Data  augmentation is  fundamentally  important  for improving the performance  of  the networks, it allows the network to learn the important features that are invariant  for  the  object  classes, rather  than  the artifact
of the training images. We have explored two different ways of doing augmentation to artificially increase the size of the dataset. 
</p>

<ul>
  <li>Random Brightness factor. Knowing that roads can dramatically change brightness due to times of the day, or weather, jittered was used to randomize brightness tones.
</li>
  <li>Rotate the image by 180° degrees on the horizontal axis</li>
<table>
  <tbody>    
    <tr>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/jsnj1Q/image04.png" alt="image04" border="0"></a>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/mfja85/image02.png" alt="image02" border="0"></a>
    </tr>
  </tbody>
</table>
</ul>

<h2 id="Optimization">Optimization</h2>
<p>Adam Optimization algorithm: I used the Adam optimization algorithm, which is an extension to stochastic gradient descent except for Stochastic gradient descent maintains a single learning rate (termed alpha) for all weight updates and the learning rate does not change during training.</p>

<a href="https://arxiv.org/abs/1412.6980">Adam embraces the benefits of both AdaGrad and RMSProp:</a>
* Straightforward to implement.
* Computationally efficient.
* Little memory requirements.
* Invariant to diagonal rescale of the gradients.
* Well suited for problems that are large in terms of data and/or parameters.
* Appropriate for non-stationary objectives.
* Appropriate for problems with very noisy/or sparse gradients.
* Hyper-parameters have intuitive interpretation and typically require little tuning.

<h2 id="architecture">Architecture</h2>
<p>The overall strategy for developing the model architecture was to use a known architecture model as a base start and modifying it as required. 

One of the models I tried was NVIDIA's model <a href="https://arxiv.org/pdf/1604.07316v1.pdf">"End to End Learning for Self-Driving Cars"</a> 5 convolution layers with filter size 5x5, 3x3, and 2x4, but the result were not very good. 
On the other hand, I used end GoogleNet stem (the first part of the architecture, with some twists) and I was able to have very good results with that one. With this architecture, the car can complete multiple laps around the track with no issues. The model has one normalization layer, ELU(Exponential linear unit) activation layer after every layer are used to introduce non-linearity, and zero padding feature to control the spatial size of the output volumes and to smooth the training where neurons don’t fit neatly and symmetrically across the input. Training time is about 94s per epoch, and the validation loss 0.0117.

33240/33240 [==============================] - 94s - loss: 0.0104 - val_loss: 0.0117

</p>
<table>
  <thead>
    <tr>
      <th style="text-align: center"><strong>Layer Type</strong></th>
      <th style="text-align: center"><strong>Channels</strong></th>
      <th style="text-align: center"><strong>Size</strong></th>
      <th style="text-align: center"><strong>Output></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center">Input</td>
      <td style="text-align: center">1</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">75, 320, 3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">7x7</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">MaxPooling</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">2X2</td>
      <td style="text-align: center">19, 80, 64</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">1x1</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">193</td>
      <td style="text-align: center">3x3</td>
      <td style="text-align: center">-</td>
    </tr>
    <tr>
      <td style="text-align: center">MaxPooling</td>
      <td style="text-align: center">193</td>
      <td style="text-align: center">2x2</td>
      <td style="text-align: center">4, 10, 193</td>
    </tr>
    <tr>
      <td style="text-align: center">AveragePooling</td>
      <td style="text-align: center">193</td>
      <td style="text-align: center">2x2</td>
      <td style="text-align: center">2, 5, 193</td>
    </tr>
    <tr>
      <td style="text-align: center">Flatten</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">1930</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">1500</td>
      <td style="text-align: center">Dropout 0.2</td>
      <td style="text-align: center">1500</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">500</td>
      <td style="text-align: center">Dropout 0.2</td>
      <td style="text-align: center">500</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">1</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">1</td>
    </tr>
  </tbody>
</table>
<p>
The model used an adam optimizer, so the learning rate was not tuned manually (model.py)
</p>

<h2 id="overfitting">Overfitting</h2>
<p>
To reduce overfitting in the model, the model contains two dropout layers in the first two fully-connected layers and Max Polling Layers periodically inserted an in-between successive Conv layers. Polling Layer used has filters of size 2x2 applied with a stride of 2 down-sample every depth slice, discarding 75% of the activation. Without dropout, the network ex-hibits substantial overfitting. Dropout roughly doubles the number of iterations required to converge.(model.py)
</p>
<p>
Dropout technique consists of setting to zero the output of each hidden neuron with probability 0.2. The neurons which are “dropped out” in this way do not contribute to the forward pass and do not participate in back-propagation. So every time an input is presented, the neural network samples a different architecture,but all these architectures share weights. This technique reduces complex co-adaptations of neurons, since a neuron cannot rely on the presence of particular other neurons.  It is, therefore, forced to learn more robust features that are useful in conjunction with many different random subsets of the other neurons.<a href="http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks">(6)</a>
</p>

<h2 id="challenges">Challenges</h2>
<p>
There were two spots where the vehicle fell off the track. One of the spots was the curve with dirt on the side and the other spot was at a sharp curve.

To improve the driving behavior in the dirt curve, I recorded more data from the dirt curve and in combination with the data already being used, I was able to pass that part. To resolve the second issue, I increased the offset for the side images to 2.8 and incorporate it to my training data as a set of horizontal flipped side images with their corresponding inverse label. I noticed that a small offset to the side images were causing the car to get too close to the sides on sharp curves; causing the car to get off the road.
</p>


<h2 id="references">References</h2>
<ul>
  <li>(1) Stanford.edu, “CS231 Convolutional Neural Networks”, <a href="http://cs231n.github.io/convolutional-networks/">link</a></li>
  <li>(2) Karen Simonyan, Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition”, <a href="http://arxiv.org/abs/1409.1556">link</a></li>
  <li>(3) NVIDIA Corporation, “End to End Learning for Self-Driving Cars”, <a href="https://arxiv.org/pdf/1604.07316v1.pdf">link</a></li>
  <li>(4) Ren Wu, Shengen Yan, Hi Shan, Qingqing Dang, Gang Sun, “Deep Image: Scaling up Image Recognition”, <a href="http://arxiv.org/vc/arxiv/papers/1501/1501.02876v1.pdf">link</a></li>
  <li>(5) Djork-Arne Clevert, Thomas Unterthiner & Sepp Hochreiter, “Fast and Accurate Deep Network Learning by Exponential Linear Units (ELUs)”, <a href="https://arxiv.org/pdf/1511.07289.pdf">link</a></li>
  <li>(6) Geoffrey E. Hinton, Ilya Sutskever & Alex Krizhevsky, “ImageNet Classification with Deep Convolutional Neural Networks”, <a href="http://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks">link</a></li>
  <li>(6) Adam: A Method for Stochastic Optimization, <a href="https://arxiv.org/abs/1412.6980">link</a></li>

</ul>

  </div>

  <div class="date">
    Written on Jan 20, 2017
  </div>
  </body>
</html>
