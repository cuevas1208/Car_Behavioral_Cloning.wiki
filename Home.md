<body>
  <h1>Using Keras CNN to clone driving behavior
  </h1>
  <div class="entry">
<p></p>
 
<p>This is a convolution neural network with data augmentation. It successfully clones the behavior of a car to drive around a track. The trained model is validated in a simulation </p>

<h2 id="Dataset">Dataset</h2>
<p> 
The data set consists of image data and steering angles to train a neural network and then uses this model to drive the car autonomously around the track. 

To exclude the features that are invariant for the training model, the images have been cropped to limit the view to the road
</p>

<table>
  <tbody>    
    <tr>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/kDUWgQ/image03.png" alt="image03" border="0"></a>
      <a href="https://imgbb.com/"><img src="https://image.ibb.co/mARivk/image00.png" alt="image00" border="0"></a>
    </tr>
  </tbody>
</table>

<h2 id="architecture">Architecture</h2>
<p>Using 5 convolution layers with filter size 5x5, 3x3, and 2x4 (Similar to <a href="https://arxiv.org/pdf/1604.07316v1.pdf">NVIDIA model</a>). ELU(Exponential linear unit) activation layer after every layer. 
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
      <td style="text-align: center">66, 320, 3</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">24</td>
      <td style="text-align: center">5x5</td>
      <td style="text-align: center">30, 79, 24</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">36</td>
      <td style="text-align: center">5x5</td>
      <td style="text-align: center">24, 38, 36</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">48</td>
      <td style="text-align: center">5x5</td>
      <td style="text-align: center">9, 17,  48</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">64</td>
      <td style="text-align: center">3x3</td>
      <td style="text-align: center">4, 8, 64</td>
    </tr>
    <tr>
      <td style="text-align: center">Convolution</td>
      <td style="text-align: center">128</td>
      <td style="text-align: center">2x4</td>
      <td style="text-align: center">2, 3, 128</td>
    </tr>
    <tr>
      <td style="text-align: center">Fully connected</td>
      <td style="text-align: center">768</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">768</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">384</td>
      <td style="text-align: center">Dropout 0.2</td>
      <td style="text-align: center">384</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">96</td>
      <td style="text-align: center">Dropout 0.2</td>
      <td style="text-align: center">96</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">50</td>
      <td style="text-align: center">Dropout 0.2</td>
      <td style="text-align: center">50</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">10</td>
      <td style="text-align: center">Dropout 0.5</td>
      <td style="text-align: center">10</td>
    </tr>
    <tr>
      <td style="text-align: center">Dense</td>
      <td style="text-align: center">1</td>
      <td style="text-align: center">-</td>
      <td style="text-align: center">1</td>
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


<ul>
  <li>Stanford.edu, “CS231 Convolutional Neural Networks”, <a href="http://cs231n.github.io/convolutional-networks/">link</a></li>
  <li>Karen Simonyan, Andrew Zisserman, “Very Deep Convolutional Networks for Large-Scale Image Recognition”, <a href="http://arxiv.org/abs/1409.1556">link</a></li>
  <li>NVIDIA Corporation, “End to End Learning for Self-Driving Cars”, <a href="https://arxiv.org/pdf/1604.07316v1.pdf">link</a></li>
  <li>Ren Wu, Shengen Yan, Hi Shan, Qingqing Dang, Gang Sun, “Deep Image: Scaling up Image Recognition”, <a href="http://arxiv.org/vc/arxiv/papers/1501/1501.02876v1.pdf">link</a></li>
  <li>Djork-Arne Clevert, Thomas Unterthiner & Sepp Hochreiter, “Fast and Accurate Deep Network Learning by Exponential Linear Units (ELUs)”, <a href="https://arxiv.org/pdf/1511.07289.pdf">link</a></li>
</ul>

  </div>

  <div class="date">
    Written on Jan 20, 2017
  </div>
  </body>
</html>
