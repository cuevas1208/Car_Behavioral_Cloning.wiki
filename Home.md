<body>
  <h1>Using Keras CNN to clone driving behavior
  </h1>
  <div class="entry">
<p></p>

<p>This is a convolution neural network with data augmentation. It clones successfully the behavior of a car to drive to drive around a track. The trained model is validated ins a simulation </p>

<h2 id="architecture">Architecture</h2>
<p>
INPUT => CONV 5X5, MAXPOOL 3x3 => CONV 5X5, MAXPOOL 3x3 => CONV 5X5, MAXPOOL 3x3 => CONV 3X3, strides 2x2 => 
         CONV 2X4, strides 2x4 => FC => Dense(384) => Dense(96) => Dense(50) => Dense(10) => Dense(1)
</p>
<p>I am using 5 convolution layers with filter size 5x5, 3x3, and 2x4. ELU activations after every layer. After the convolution layers I am using 2 hidden layers with dropout and a 43 output. 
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
of the training images. We have explored many different ways of doing augmentation to artificially increase the size of the dataset. 
</p>

<ul>
  <li>Random rotations between -20 and 20 degrees.</li>
  <li>Zoom factor increase of 1.3.</li>
  <li>Random Brightness factor</li>
  <li>Shear</li>
  <li>Translation</li>
</ul>

<p>
Knowing that traffic signs can dramatically change brightness dues to times of the day, or weather, jittered was used to randomizing brightness tones.
</p>

<a href="https://ibb.co/kbiWbF"><img src="https://preview.ibb.co/eCe4wF/augment.png" alt="augment" border="0"></a><br /><br />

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
