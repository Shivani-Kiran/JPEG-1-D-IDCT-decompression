# JPEG-1-D-IDCT-decompression
### Low-Power Image Decompression using Sparsity Aware 1-D IDCT HMAC Accelerators with  Probability-Driven Hybrid Approximate MAC Units 

The following paper is a study of approximation in JPEG decompression. The aim of this research is to accelerate the 1-D IDCT bottleneck, while reducing latency, area and power. Achieving this was made possible by using hybrid MAC units that were modified to include approximation.

### NOVELTY:
Implementation of approximation and zero skipping to reduce number of computations done for the inputs.

This is the flow of the project:

### STANDARD JPEG IMAGES - IMAGE TESTBENCH
http://www.dip.ee.uct.ac.za/imageproc/stdimages/greyscale/
These JPEG images are greyscale and have dimension divisible by 8. Images are downloaded and processed in the software coprocessor to get de-quantized inputs. The inputs are arranged in a zig-zag order in 8x8 blocks. 

### SPARSITY ANALYSIS
The images are checked for the number of zeros.  A higher number of zeros ensures maximum utilization of zero skipping mechanism - ICG

### ZERO SKIPPING
Input compressed data and IDCT coefficients are 8x8 matrices. Each input is 8 bits. An 8-bit NOR gate is used for every input to check the value. Non-zero values go to the MAC units while ICG is implemented when zeros are present.

### HMAC
These Hybrid MAC units have eight 8-bit H-Mult, one 16-bit H-Reduction and one 32-bit Accumulator. Each of the units is made of a predefined placement of approximate compressors and accurate compressors.
The approximate compressors 

### RECONSTRUCTIION
The outputs of the accumulators are placed in separate lines and reconstructed in software. The images are compared with the standard pictures using PSNR and SSIM values. 

### RESULTS

| Hardware Metric | Standard Baseline IDCT Accelerator  | Proposed IDCT Accelerator  | Resource Saved  |
| :--- | :---: | ---: | ---: |
| Total Power of Logic in Watt (W)  |6.37588e-04 | 5.22924e-04 | 17.98% Total power reduction  |
| Total Silicon Area  | 18,055.849e-06 | 14,873.058e-06  | 17.63% area savings  |
| Critical Path Delay in pico seconds (ps)  | 6740 | 1189 | 82.36% critical path reduction  |

The above table shows the isolated accelerator's hardware metrics in synthesis reports. Each image from the sampled set crossed the threshold for both PSNR (30dB) and SSIM (0.90). This project was tested on 8 images.

### FUTURE WORK 
- Current images are of specific parameters- greyscale and 8x8. The accelerator results need testing on a wider testbed.
- Each input is currently only 8-bit. Values of the original pixels can be lower or higher than -128 to +127.
- The relationship between sparsity and accuracy of results needs to be further researched upon.
- Application of same accelerator to 2-D can be tested
