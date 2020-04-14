# Summary read papers

## Memorization in Overparameterized Autoencoders

[Link](https://openreview.net/pdf?id=BJeZw4B334)

### Relevant Information

+ Common architecture is the U-Shape when doing image-image, see Ronnerbergere et al. 2015
  
+ How linear AE&#39;s have strong memorization and how CAE&#39;s is quite different but depending on amount of parameters may have string memorization
  

## Stacking Denoising AE&#39;s

[Link](http://www.jmlr.org/papers/volume11/vincent10a/vincent10a.pdf)

#### Relevant information

+ Different corruption methods among those the Salt and Pepper method that is mainly used for binary images (which we&#39;ll probably use)
  
+ Talks about how the stacking is done and what classifier you might want to use in the end
  

## Denoising VAE&#39;s

[Link](https://www.aaai.org/ocs/index.php/AAAI/AAAI17/paper/view/14213/14374)

#### Relevant information

+ Compares the performance between VAE&#39;s that are trained with and without noise.
  
+ Opens up discussion for what might be a good heuristic for the corruption/noise part
  

## Adaptive Multi-Column DNN

[Link](https://sites.google.com/site/nips2013amcssda/#TOC-Visualization-of-denoising-performance-on-MNIST-digits)

[Similar paper](https://ieeexplore-ieee-org.focus.lib.kth.se/stamp/stamp.jsp?tp=&arnumber=7279746)

#### Relevant information

+ Uses a set of Stacked Sparse Denoising AE&#39;s in order to be able to handle any type of noise, making the network more general as one does not have to have an assumption about how the images might be corupted

## Related projects

#### AMC - SSDA
[Git](https://github.com/Vraj531/AMC-SSDA)
  
## Other relevant material

[Implementation of Convolutional AE using keras on MNIST](https://towardsdatascience.com/convolutional-autoencoders-for-image-noise-reduction-32fce9fc1763)