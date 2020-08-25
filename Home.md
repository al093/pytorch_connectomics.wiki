# Welcome to the 3D Instance Skeletonization Wiki

We summarize here the steps and code needed to be run for generating a training dataset for skeleton prediction. 
[SegEM](http://segem.brain.mpg.de/data/) dataset is used as an exemplary dataset. We only utilize the ground truth skeletons from the dataset for training and evaluation. For Harvard users, a simplified processed version of SegEM skeleton data is stored at: `/n/pfister_lab2/Lab/vcg_connectomics/EM/segEM/skeletonData/processed/`. A script to visualize the data in [Neuroglancer](https://github.com/google/neuroglancer) is also provided there.

As described in my [masters thesis](https://github.com/al093/tum-thesis-latex/blob/master/thesis_alok.pdf) we encode skeletons into a flux field and train a U-net to predict the flux. Decoding skeletons from flux is achieved by thresholding divergence of the predicted flux field.

Below steps will describe the complete process of training data generation, model training, prediction, and skeleton decoding.
It is recommended to use a VM environment with Python 3 installed in it.
 
### 1.  Generate Flux training data.

1.1 Clone repository: github.com/al093/instance-skeletonization-scripts. It contains different scripts needed for pre and post processing skeleton data.

1.2 Clone the python3 branch of the repository: github.com/donglaiw/ibexHelper. It contains code for segmentation to skeleton generation. Build and install it as described in the Readme.

1.3 Run createSkeletonsTrainData.py. The ## MAIN SCRIPT ## sections contains path of the training and testing volumes of different datasets. For this example use the SegEM paths. Specify a output path of your choice in the variable `output_path_base`.

The skeleton file path points to an h5 file which contain the skeleton nodes and edges, in a predefined format. The script interpolates the skeletons using splines and further creates flux field volumes needed for training. It also creates other files for interpolated skeletons, context fields etc. The script also creates skeleton data for multiple scales, for demonstration i suggest you to only generate data for 1.0 scale, by setting `scaling_dict = {1.0:'1_0x'}`, also to debug the script it might be useful to avoid parallel processing of the skeletons, so disable that by setting `num_proc = 0`

1.4 Visualize the context and the flux fields in Neurglancer(NG) using a helper script created by me [here](https://github.com/al093/pytorch_connectomics/blob/master/scripts/visualize.py). If you dont have NG, install it first: `pip install neuroglancer`

1.4.1 Run the script with `python -i visualize.py`, and visualize the output files by calling appropriate `show()` methods, as below:
```console
term:~$ res = [11, 11, 28]

term:~$ im = read_hf('/n/pfister_lab2/Lab/vcg_connectomics/EM/segEM/skeletonData/processed/cortex_training_raw.h5')
term:~$ show_array(im/255.0, 'im-train') # image volume

term:~$ show_skeleton('/n/pfister_lab2/Lab/vcg_connectomics/EM/segEM/skeletonData/processed/cortex_training_skeletons.h5') # ground truth label from segEM

term:~$ output_base_path = 'the/output/path/you/saved/skeleton/data/into'
term:~$ show(output_base_path + 'skeleton_context.h5', 'skel-context') # processed dilated skeletons
term:~$ show_grad_as_color(output_base_path + 'grad_distance_context.h5', 'skel-flux') # skeleton flux - the target training volume.
```

### 2.  Train model for Flux.

After we have got the gt flux volumes, we can start training our model. To train for flux, the script trainFlux.py needs to be called with appropriate arguments:

I would suggest to have a 'job' file which can be saved for later reference as below. All the h5 files needed for training are created by `createSkeletonsTrainData.py`. At this stage we just need to fill in appropriate values for every argument.

```
#!/bin/bash
python trainFlux.py -- \
-o <path to save model files, ./output> \ 
-en <experiment name, my_first_flux_training?> \
-lr <learning rate, 1e-3?> \
--iteration-total <total iterations, 40000?> \
--iteration-save <save iteration per this step, 2000?> \
-g <num gpus to use, 4?> \
-c <num of dataloading threads, 10?> \
-b <batch size, 8?> \
-mi <model input size, maybe 32, 128, 128> \
-ac <model architecture, keep fluxNet> \
--task <keep 4 for flux training> \
--out-channel <keep 3 for flux> \
--in-channel <keep 1 for flux> \
--data-aug <True if you want data augmentation>
-dn <path to segEM image files, seperated by '@' and same for other arguments below>
-fn <path to segEM flux files: grad_distance_context.h5>
-ln <path to segEM flux context files: skeleton_context.h5 >
-sp <path to segEM sampling locations file: context_positions.h5>
-skn <path to segEM skeleton file: skeleton.h5>
```

To visualize the training curves a Tensorboard server can be started in the output dir. 

### 3. Running evaluation to judge performance.

 Work in progress...