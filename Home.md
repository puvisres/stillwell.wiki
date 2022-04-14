# Welcome to the stillwell wiki!

This is to give a rough outline of the steps to transfer the Richard Stillwell collection from a not very secure Omeka installation hosted on a computer in A&A to something more sustainable. The Omeka site is here: [https://vrc.princeton.edu/researchphotographs/s/stillwell/page/intro](https://vrc.princeton.edu/researchphotographs/s/stillwell/page/intro)

Things we need to do: 
* figure out where to host the application 
* figure out how to host the image files (we have an AWS S3 bucket) and are trying serverless-iiif but not quite there yet
* convert the TIFFs to pyramidal TIFFS using libvips (there are roughly 1200 images)
