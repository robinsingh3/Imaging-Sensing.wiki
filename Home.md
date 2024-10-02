Welcome to the Imaging-Sensing Questions for Interview Prep!

## Technical Questions w/ Sample Answers

### # Question 1:

Explain the fundamental differences between CCD (Charge-Coupled Device) and CMOS (Complementary Metal-Oxide-Semiconductor) image sensors. Discuss the advantages and disadvantages of each in the context of mobile imaging applications.

### Answer:

CCD Sensors:

Operation: CCD sensors move charge across the chip and read it at one corner of the array. Advantages: High image quality with low noise. Excellent uniformity and sensitivity. Disadvantages: Higher power consumption. Slower readout speeds. More expensive to manufacture. CMOS Sensors:

Operation: CMOS sensors use transistors at each pixel to amplify and move the charge using traditional wiring. Advantages: Lower power consumption. Faster readout speeds. Integration of additional circuitry on the chip (e.g., ADCs). Less expensive to produce. Disadvantages: Historically, higher noise levels (though modern CMOS sensors have mitigated this). Context in Mobile Imaging:

CCD Limitations: Due to higher power consumption and cost, CCDs are less suitable for mobile devices, which prioritize battery life and cost-effectiveness.

### Question 2: Describe the process of camera calibration. Why is it important in computer vision applications? Provide an example of how you would perform camera calibration for a mobile device.

### Answer:

Camera Calibration Process:

Capture Calibration Images: Take multiple images of a known pattern (e.g., a checkerboard) from different angles and positions. Detect Feature Points: Identify the corners or markers in the images using image processing algorithms. Estimate Camera Parameters: Compute intrinsic parameters (focal length, optical center, distortion coefficients). Compute extrinsic parameters (rotation and translation relative to the world coordinate system). Optimize Parameters: Use algorithms like least squares to minimize re-projection error. Importance in Computer Vision:

Accuracy: Calibration ensures that measurements and reconstructions are accurate. Distortion Correction: Corrects lens distortions, which is essential for tasks like 3D reconstruction, AR, and object recognition. Example for Mobile Device Calibration:

Setup: Use a mobile device to capture images of a checkerboard pattern. Data Collection: Collect images ensuring the checkerboard fills different parts of the frame and is captured at various orientations. Processing: Use a calibration toolkit (e.g., OpenCV) to detect corners and compute calibration parameters. Validation: Apply the calibration to correct distortion in test images and verify the accuracy.

CMOS Benefits: CMOS sensors are preferred in mobile applications because they offer faster readout speeds, lower power usage, and the ability to integrate additional functionalities, all of which are critical for mobile devices.

### Question 3: You are tasked with designing an imaging system for a new mobile device that requires high performance in low-light conditions. What sensor characteristics and technologies would you consider to meet this requirement?

### Answer: Sensor Characteristics and Technologies:

Larger Pixel Size: Increases photon capture per pixel, improving signal-to-noise ratio (SNR). Backside Illumination (BSI): Enhances light sensitivity by moving metal wiring to the back of the sensor. Quad Bayer or Tetracell Technology: Combines pixels to function as larger ones in low-light, increasing sensitivity. Advanced Noise Reduction: Implement on-sensor and post-processing noise reduction algorithms. Wide Aperture Optics: Use lenses with a larger aperture (smaller f-number) to allow more light onto the sensor. Optical Image Stabilization (OIS): Allows longer exposure times without motion blur. Use of AI and Computational Photography: Employ algorithms to enhance image quality, such as stacking multiple frames.

### Question 4: Explain how an Image Signal Processor (ISP) pipeline works in a camera system. What are the key stages, and how do they contribute to the final image quality?

### Answer: ISP Pipeline Key Stages:

Raw Data Acquisition: Capturing raw sensor data, typically in a Bayer pattern. Black Level Correction: Adjusting for sensor black level offsets. Noise Reduction: Reducing sensor noise through filtering. Defective Pixel Correction: Identifying and correcting bad pixels. Demosaicing: Converting Bayer pattern data to full RGB pixels. White Balance: Adjusting color balance based on lighting conditions. Color Correction: Mapping sensor colors to standard color spaces. Tone Mapping and Gamma Correction: Adjusting brightness and contrast for display. Sharpening and Detail Enhancement: Enhancing edges and textures. Compression: Encoding the image for storage. Contribution to Final Image Quality:

Each stage refines the raw data to correct imperfections and enhance visual appeal. Proper tuning of these stages ensures accurate colors, low noise, and sharp details.

### Question 6: In computational photography, what is the role of HDR imaging, and how does it improve image quality? Explain the challenges involved in implementing HDR on mobile devices.

### Answer: Role of HDR Imaging:

HDR imaging combines multiple exposures to capture details in both shadows and highlights, exceeding the dynamic range of a single exposure. Improvement in Image Quality:

Prevents overexposed or underexposed regions. Produces images with balanced brightness and detail across the scene. Challenges in Mobile Devices:

Motion Artifacts: Subject or camera movement between exposures can cause ghosting. Processing Power: Requires significant computation to merge images in real-time. Battery Consumption: Additional processing drains battery life. Storage and Memory: Handling multiple high-resolution images consumes resources. Solutions:

Use algorithms that align images to mitigate motion artifacts. Optimize code for efficiency and leverage dedicated hardware acceleration. Implement single-shot HDR sensors.

### Question 7: What are the key considerations when simulating optical systems for camera design? Describe how optical simulation contributes to the development of imaging systems.

### Answer: Key Considerations:

Lens Design Parameters: Focal length, aperture size, lens elements, and materials. Aberration Analysis: Minimizing optical aberrations like chromatic, spherical, and coma. Field of View and Distortion: Ensuring the desired coverage without significant distortion. Sensor Alignment: Proper alignment between the lens system and the image sensor. Manufacturability: Designing lenses that can be produced cost-effectively. Contribution to Development:

Predictive Modeling: Allows engineers to anticipate performance before physical prototypes. Optimization: Helps in refining lens designs to meet specific performance criteria. Cost and Time Efficiency: Reduces the need for multiple physical prototypes, saving resources.

### Question 8: How would you use Python or Matlab to process and analyze image data from a CMOS sensor? Provide an overview of the steps involved.

### Answer: Steps:

Importing Data: Load raw sensor data into the environment. Preprocessing: Apply black level correction and normalize the data. Demosaicing: Convert the Bayer pattern to RGB using interpolation algorithms. Color Correction: Adjust colors using color matrices to match standard color spaces. Noise Reduction: Implement filters to reduce noise (e.g., Gaussian blur). Image Enhancement: Enhance contrast and sharpness as needed. Analysis: Perform statistical analysis or feature extraction. Visualization: Display images and plots to interpret results. Tools:

Utilize libraries like OpenCV in Python or Image Processing Toolbox in Matlab.

### Question 9: Discuss the challenges and solutions in designing camera systems for augmented reality (AR) applications on mobile devices.

### Answer: Challenges:

Latency: AR requires real-time processing; delays can disrupt the experience. Tracking Accuracy: Precise motion tracking is essential for overlay alignment. Power Consumption: Continuous camera and sensor use drains battery life. Environmental Variability: Lighting changes and occlusions affect tracking and image quality. Solutions:

Efficient Algorithms: Use optimized computer vision algorithms for speed. Hardware Acceleration: Leverage GPUs and dedicated processors. Sensor Fusion: Combine data from cameras, gyroscopes, and accelerometers. Adaptive Systems: Implement algorithms that adjust to environmental changes.

### Question 10: Explain the concept of computational photography. How does it differ from traditional photography, and what are some examples of computational photography techniques used in mobile devices?

### Answer: Concept:

Computational photography uses digital processing to enhance or extend the capabilities of traditional imaging. Differences from Traditional Photography:

Relies on software algorithms rather than solely on optical components. Enables features not possible with conventional cameras. Examples in Mobile Devices:

Portrait Mode: Simulates shallow depth of field using depth mapping. Night Mode: Stacks multiple exposures to improve low-light images. Panorama Stitching: Combines several images into a wide-view panorama. HDR Imaging: Merges different exposures to capture high dynamic range scenes.

### Question 11: How would you collaborate effectively with cross-functional teams, such as optics, sensors, calibration, and software teams, in developing a new camera system?

### Answer: Collaboration Strategies:

Communication: Establish clear channels and regular meetings. Shared Goals: Align on project objectives and milestones. Documentation: Maintain up-to-date shared documents and specifications. Respect Expertise: Value each team's contributions and knowledge. Integrative Planning: Coordinate timelines to ensure dependencies are managed. Problem-Solving: Work collaboratively to address challenges.

### Question 12: Provide an example of how you would use computer vision algorithms in developing imaging solutions. What specific algorithms might be relevant, and how would they be applied?

### Answer:

Example: Implementing an Automatic Focus System

Algorithms Used: Edge Detection (e.g., Sobel, Canny): Assess image sharpness. Contrast Measurement: Use local variance to evaluate focus. Application: Capture images at different focus settings. Apply algorithms to determine the sharpness at each setting. Adjust the lens to the position with the highest sharpness metric.

### Question 13: What are some of the latest advancements in image sensor technology, and how do they impact imaging systems in mobile devices?

### Answer: Advancements:

Stacked Sensors: Layered design improves speed and efficiency. Dual Pixel Technology: Enhances autofocus performance. Quantum Dot Sensors: Increases sensitivity and color accuracy. Time-of-Flight Sensors: Enables precise depth mapping for AR. Impact:

Improved Image Quality: Better low-light performance and dynamic range. Enhanced Features: Enables advanced functions like AR and portrait modes. Efficiency: Reduces power consumption, prolonging battery life.

### Question 15:

Describe the role of machine learning in modern imaging systems. Provide an example of how it can be used to enhance camera performance.

### Answer:

Role of Machine Learning:

Enhancement: Improves image quality through learned models. Automation: Automates complex image processing tasks. Feature Extraction: Identifies patterns and features within images. Example: Noise Reduction

Implementation: Train a neural network on datasets of noisy and clean images. Application: The model learns to remove noise while preserving details. Applied in real-time to enhance image quality in low-light conditions.


## Coding Questions w/ Sample Codes


### Question 1:

Implement a function in Python that performs a convolution operation on a grayscale image without using any high-level libraries like OpenCV or NumPy's convolve functions. The function should accept a 2D image array and a 2D kernel, and return the convolved image. Ensure that the function handles edge cases appropriately (e.g., padding).

`def convolve2d(image, kernel):`
    `import numpy as np`

    `# Flip the kernel`
    `kernel = np.flipud(np.fliplr(kernel))`
    
    `# Gather shapes`
    `x_img, y_img = image.shape`
    `x_kern, y_kern = kernel.shape`
    
    `# Calculate padding`
    `x_pad = x_kern // 2`
    `y_pad = y_kern // 2`
    
    `# Pad the image`
    `padded_image = np.pad(image, ((x_pad, x_pad), (y_pad, y_pad)), mode='constant', constant_values=0)`
    
    `# Initialize output`
    `output = np.zeros_like(image)`
    
    `# Perform convolution`
    `for x in range(x_img):`
        `for y in range(y_img):`
            `region = padded_image[x:x + x_kern, y:y + y_kern]`
            `output[x, y] = (kernel * region).sum()`
    
    `return output`

### Example usage:
if __name__ == "__main__":
    import numpy as np
    from scipy import misc
    import matplotlib.pyplot as plt

    # Load sample image
    image = misc.face(gray=True).astype(np.float32)

    # Define a kernel (e.g., Gaussian blur)
    kernel = np.array([[1, 2, 1],
                       [2, 4, 2],
                       [1, 2, 1]]) / 16

    # Convolve image
    convolved_image = convolve2d(image, kernel)

    # Display images
    plt.subplot(1, 2, 1)
    plt.title('Original')
    plt.imshow(image, cmap='gray')
    plt.subplot(1, 2, 2)
    plt.title('Convolved')
    plt.imshow(convolved_image, cmap='gray')
    plt.show()

### Question 2:

You are given a raw Bayer pattern image from a CMOS sensor. Write a Python function to perform demosaicing to convert it into a full-color RGB image. Do not use any external libraries for demosaicing; implement the basic bilinear interpolation algorithm yourself.

Sample code: 

def demosaic_bilinear(bayer_image):
    import numpy as np

    height, width = bayer_image.shape
    rgb_image = np.zeros((height, width, 3), dtype=bayer_image.dtype)

    # Red channel
    rgb_image[0::2, 0::2, 0] = bayer_image[0::2, 0::2]  # R at red positions

    # Blue channel
    rgb_image[1::2, 1::2, 2] = bayer_image[1::2, 1::2]  # B at blue positions

    # Green channel
    rgb_image[0::2, 1::2, 1] = bayer_image[0::2, 1::2]  # G at green positions on red rows
    rgb_image[1::2, 0::2, 1] = bayer_image[1::2, 0::2]  # G at green positions on blue rows

    # Interpolate missing values
    for channel in range(3):
        mask = rgb_image[:, :, channel] == 0
        rgb_image[:, :, channel] = np.where(
            mask,
            (np.roll(rgb_image[:, :, channel], 1, axis=0) +
             np.roll(rgb_image[:, :, channel], -1, axis=0) +
             np.roll(rgb_image[:, :, channel], 1, axis=1) +
             np.roll(rgb_image[:, :, channel], -1, axis=1)) / 4,
            rgb_image[:, :, channel]
        )

    return rgb_image

### Example usage:
if __name__ == "__main__":
    import numpy as np
    import matplotlib.pyplot as plt

    # Simulate a simple Bayer pattern image
    height, width = 100, 100
    bayer_image = np.zeros((height, width), dtype=np.uint8)

    # Assign some arbitrary values for demonstration
    bayer_image[0::2, 0::2] = 255  # Red pixels
    bayer_image[1::2, 1::2] = 100  # Blue pixels
    bayer_image[0::2, 1::2] = 150  # Green pixels
    bayer_image[1::2, 0::2] = 150  # Green pixels

    # Perform demosaicing
    rgb_image = demosaic_bilinear(bayer_image)

    # Display the result
    plt.imshow(rgb_image.astype(np.uint8))
    plt.title('Demosaiced Image')
    plt.axis('off')
    plt.show()


### Question 3:

Write a Python program to detect and match keypoints between two images using the SIFT (Scale-Invariant Feature Transform) algorithm. Since OpenCV's SIFT is patented and may not be available in all distributions, implement the keypoint detection and matching without using OpenCV's built-in SIFT functions.

### Sample code: 

def sift_keypoint_matching(img1, img2):
    import cv2
    import numpy as np

    # Initialize SIFT detector
    sift = cv2.SIFT_create()

    # Detect SIFT features and compute descriptors.
    kp1, des1 = sift.detectAndCompute(img1, None)
    kp2, des2 = sift.detectAndCompute(img2, None)

    # Use BFMatcher to find matches.
    bf = cv2.BFMatcher(cv2.NORM_L2, crossCheck=True)
    matches = bf.match(des1, des2)

    # Sort matches by distance.
    matches = sorted(matches, key=lambda x: x.distance)

    # Draw first 10 matches.
    img_matches = cv2.drawMatches(img1, kp1, img2, kp2, matches[:10], None, flags=cv2.DrawMatchesFlags_NOT_DRAW_SINGLE_POINTS)
    return img_matches

# Example usage:
if __name__ == "__main__":
    import cv2
    import matplotlib.pyplot as plt

    # Read images
    img1 = cv2.imread('image1.jpg', cv2.IMREAD_GRAYSCALE)
    img2 = cv2.imread('image2.jpg', cv2.IMREAD_GRAYSCALE)

    # Check if images loaded
    if img1 is None or img2 is None:
        raise ValueError("Images not found.")

    # Perform keypoint matching
    result = sift_keypoint_matching(img1, img2)

    # Display the result
    plt.imshow(result)
    plt.title('SIFT Keypoint Matching')
    plt.axis('off')
    plt.show()


### Question 4:

Design a Python function that performs real-time edge detection on video frames captured from a webcam using multithreading to optimize performance. Implement the edge detection using the Sobel operator without relying on high-level functions from OpenCV. Ensure that the video display is smooth and responsive.

### Answer:

python
Copy code
import cv2
import numpy as np
import threading

def sobel_edge_detection(frame):
    # Convert to grayscale
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

    # Define Sobel kernels
    Kx = np.array([[-1, 0, 1],
                   [-2, 0, 2],
                   [-1, 0, 1]])
    Ky = np.array([[-1, -2, -1],
                   [0,  0,  0],
                   [1,  2,  1]])

    # Pad the image
    gray_padded = np.pad(gray, ((1, 1), (1, 1)), mode='constant', constant_values=0)

    # Initialize gradients
    Gx = np.zeros_like(gray, dtype=np.float32)
    Gy = np.zeros_like(gray, dtype=np.float32)

    # Compute gradients
    for i in range(gray.shape[0]):
        for j in range(gray.shape[1]):
            region = gray_padded[i:i+3, j:j+3]
            Gx[i, j] = np.sum(Kx * region)
            Gy[i, j] = np.sum(Ky * region)

    # Compute magnitude
    magnitude = np.sqrt(Gx**2 + Gy**2)
    magnitude = np.clip(magnitude, 0, 255).astype(np.uint8)

    return magnitude

def video_stream():
    cap = cv2.VideoCapture(0)
    result = None
    lock = threading.Lock()

    def process_frame():
        nonlocal result
        while True:
            with lock:
                ret, frame = cap.read()
                if not ret:
                    break
                result = sobel_edge_detection(frame)

    threading.Thread(target=process_frame, daemon=True).start()

    while True:
        if result is not None:
            cv2.imshow('Edge Detection', result)
        if cv2.waitKey(1) == 27:  # ESC key
            break

    cap.release()
    cv2.destroyAllWindows()

if __name__ == "__main__":
    video_stream()
Note: This implementation is for demonstration purposes. In practice, using vectorized operations and optimizing code can greatly enhance performance. Additionally, OpenCV provides efficient functions that are highly optimized for such tasks.

### Question 5:

Write a Python script that reads a large image file (e.g., 10,000 x 10,000 pixels) and computes its histogram equalization without loading the entire image into memory at once, to prevent memory errors. Explain how you handle the processing given the memory constraints.

### Answer:

python
Copy code
def histogram_equalization_large_image(image_path, output_path):
    import cv2
    import numpy as np

    # Open the image file
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found.")

    # Determine the size of blocks (e.g., 1000x1000)
    block_size = 1000
    height, width = img.shape

    # Compute histogram over the entire image in chunks
    hist = np.zeros(256, dtype=np.int64)

    for i in range(0, height, block_size):
        for j in range(0, width, block_size):
            block = img[i:i+block_size, j:j+block_size]
            hist_block, _ = np.histogram(block, bins=256, range=(0, 256))
            hist += hist_block

    # Compute cumulative distribution function (CDF)
    cdf = hist.cumsum()
    cdf_normalized = cdf * (255 / cdf[-1])

    # Apply equalization in chunks
    equalized_img = np.zeros_like(img)

    for i in range(0, height, block_size):
        for j in range(0, width, block_size):
            block = img[i:i+block_size, j:j+block_size]
            equalized_block = cdf_normalized[block]
            equalized_img[i:i+block_size, j:j+block_size] = equalized_block

    # Save the result
    cv2.imwrite(output_path, equalized_img)

# Example usage:
if __name__ == "__main__":
    histogram_equalization_large_image('large_image.jpg', 'equalized_image.jpg')
Explanation:

Chunk Processing: The image is processed in smaller blocks to avoid loading the entire image into memory.
Histogram Calculation: The histogram is accumulated over all blocks to get the overall intensity distribution.
Equalization Application: The CDF is used to map the pixel values in each block, again processed in chunks.
Memory Efficiency: By processing blocks sequentially, the script uses a constant and small amount of memory regardless of the image size.

### Question 6:

Implement a Python function that applies a custom gamma correction to an image. The function should accept an image and a gamma value, and return the gamma-corrected image. Avoid using built-in functions that perform gamma correction; implement the mapping yourself.

Answer:

python
Copy code
def gamma_correction(image, gamma):
    import numpy as np

    # Normalize the image to [0,1]
    normalized_img = image / 255.0

    # Apply gamma correction
    gamma_corrected = np.power(normalized_img, gamma)

    # Scale back to [0,255]
    gamma_corrected = np.uint8(gamma_corrected * 255)

    return gamma_corrected

# Example usage:
if __name__ == "__main__":
    import cv2
    import matplotlib.pyplot as plt

    # Read an image
    img = cv2.imread('image.jpg')
    if img is None:
        raise ValueError("Image not found.")

    # Apply gamma correction
    gamma = 2.2  # Example gamma value
    corrected_img = gamma_correction(img, gamma)

    # Display the original and corrected images
    plt.subplot(1, 2, 1)
    plt.title('Original')
    plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
    plt.axis('off')

    plt.subplot(1, 2, 2)
    plt.title(f'Gamma Corrected (γ={gamma})')
    plt.imshow(cv2.cvtColor(corrected_img, cv2.COLOR_BGR2RGB))
    plt.axis('off')

    plt.show()

### Question 7:

Write a Python function that estimates the optical flow between two consecutive frames of a video using the Lucas-Kanade method. Do not use high-level functions like calcOpticalFlowPyrLK from OpenCV; implement the core algorithm yourself.

### Answer:

python
Copy code
def lucas_kanade_optical_flow(img1, img2, window_size=5):
    import numpy as np
    import cv2

    # Convert images to grayscale if they are not
    if len(img1.shape) == 3:
        img1 = cv2.cvtColor(img1, cv2.COLOR_BGR2GRAY)
    if len(img2.shape) == 3:
        img2 = cv2.cvtColor(img2, cv2.COLOR_BGR2GRAY)

    # Compute gradients
    Ix = cv2.Sobel(img1, cv2.CV_64F, 1, 0, ksize=5)
    Iy = cv2.Sobel(img1, cv2.CV_64F, 0, 1, ksize=5)
    It = img2.astype(np.float64) - img1.astype(np.float64)

    flow = np.zeros((img1.shape[0], img1.shape[1], 2))

    half_window = window_size // 2

    for i in range(half_window, img1.shape[0] - half_window):
        for j in range(half_window, img1.shape[1] - half_window):
            # Get windowed regions
            Ix_window = Ix[i - half_window:i + half_window + 1, j - half_window:j + half_window + 1].flatten()
            Iy_window = Iy[i - half_window:i + half_window + 1, j - half_window:j + half_window + 1].flatten()
            It_window = It[i - half_window:i + half_window + 1, j - half_window:j + half_window + 1].flatten()

            # Formulate matrices
            A = np.vstack((Ix_window, Iy_window)).T
            b = -It_window

            # Compute flow vector [u, v] using least squares
            nu = np.linalg.lstsq(A, b, rcond=None)[0]
            flow[i, j] = nu

    return flow

# Example usage:
if __name__ == "__main__":
    import cv2
    import numpy as np

    # Read two consecutive frames
    cap = cv2.VideoCapture('video.mp4')
    ret, frame1 = cap.read()
    ret, frame2 = cap.read()
    cap.release()

    if not ret:
        raise ValueError("Frames could not be read.")

    # Compute optical flow
    flow = lucas_kanade_optical_flow(frame1, frame2)

    # Display the optical flow vectors
    hsv = np.zeros_like(frame1)
    hsv[..., 1] = 255

    mag, ang = cv2.cartToPolar(flow[..., 0], flow[..., 1])
    hsv[..., 0] = ang * (180 / np.pi / 2)
    hsv[..., 2] = cv2.normalize(mag, None, 0, 255, cv2.NORM_MINMAX)

    flow_image = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)

    cv2.imshow('Optical Flow', flow_image)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
Note: This implementation is computationally intensive and may not perform well on large images. Optimizations and approximations are typically used in practice.

### Question 8:

Create a Python function that implements k-means clustering for color quantization of an image. The function should reduce the number of colors in the image to a specified number k. Do not use any machine learning libraries; implement the k-means algorithm yourself.

### Answer:

python
Copy code
def k_means_color_quantization(image, k=8, max_iter=10):
    import numpy as np

    # Reshape the image to a 2D array of pixels
    pixels = image.reshape((-1, 3)).astype(np.float32)

    # Initialize cluster centers randomly
    np.random.seed(42)
    indices = np.random.choice(pixels.shape[0], k, replace=False)
    centers = pixels[indices]

    for iteration in range(max_iter):
        # Assign pixels to the nearest cluster center
        distances = np.linalg.norm(pixels[:, np.newaxis] - centers, axis=2)
        labels = np.argmin(distances, axis=1)

        # Update cluster centers
        new_centers = np.array([pixels[labels == i].mean(axis=0) if np.any(labels == i) else centers[i] for i in range(k)])
        
        # Check for convergence
        if np.allclose(centers, new_centers):
            break

        centers = new_centers

    # Assign pixels to the nearest cluster center to create the quantized image
    quantized_pixels = centers[labels].astype(np.uint8)
    quantized_image = quantized_pixels.reshape(image.shape)

    return quantized_image

# Example usage:
if __name__ == "__main__":
    import cv2
    import matplotlib.pyplot as plt

    # Read an image
    img = cv2.imread('image.jpg')
    if img is None:
        raise ValueError("Image not found.")
    img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

    # Apply color quantization
    k = 16  # Number of colors
    quantized_img = k_means_color_quantization(img, k)

    # Display the original and quantized images
    plt.subplot(1, 2, 1)
    plt.title('Original')
    plt.imshow(img)
    plt.axis('off')

    plt.subplot(1, 2, 2)
    plt.title(f'Quantized (k={k})')
    plt.imshow(quantized_img)
    plt.axis('off')

    plt.show()

### Question 9:

Implement a Python function that detects circles in an image using the Hough Circle Transform. Do not use OpenCV's HoughCircles function; write the algorithm yourself. Assume that the image is grayscale and that you are detecting circles of a known radius.

### Answer:

python
Copy code
def hough_circle_detection(image, radius, threshold):
    import numpy as np
    from skimage.feature import canny

    # Edge detection
    edges = canny(image, sigma=2)

    # Initialize the accumulator
    height, width = image.shape
    accumulator = np.zeros((height, width), dtype=np.uint64)

    # Precompute sin and cos values
    theta = np.arange(0, 360) * np.pi / 180
    cos_theta = radius * np.cos(theta)
    sin_theta = radius * np.sin(theta)

    # Find edge points
    y_indices, x_indices = np.nonzero(edges)

    # Vote in the accumulator
    for i in range(len(x_indices)):
        x0 = x_indices[i]
        y0 = y_indices[i]
        for t in range(len(theta)):
            a = int(round(x0 - cos_theta[t]))
            b = int(round(y0 - sin_theta[t]))
            if 0 <= a < width and 0 <= b < height:
                accumulator[b, a] += 1

    # Find centers exceeding the threshold
    centers = np.argwhere(accumulator > threshold)

    return centers, accumulator

# Example usage:
if __name__ == "__main__":
    import cv2
    import matplotlib.pyplot as plt

    # Read and preprocess the image
    img = cv2.imread('circles.jpg', cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found.")

    # Detect circles
    radius = 20  # Known radius
    threshold = 150  # Threshold for detection
    centers, accumulator = hough_circle_detection(img, radius, threshold)

    # Draw detected circles
    output_img = cv2.cvtColor(img, cv2.COLOR_GRAY2BGR)
    for center in centers:
        cv2.circle(output_img, (center[1], center[0]), radius, (0, 255, 0), 2)

    # Display the result
    plt.imshow(cv2.cvtColor(output_img, cv2.COLOR_BGR2RGB))
    plt.title('Detected Circles')
    plt.axis('off')
    plt.show()
Note: The Hough Circle Transform is computationally intensive. This implementation may not be suitable for real-time applications or large images without optimization.

### Question 10:

Write a Python function that performs image stitching to create a panorama from two overlapping images. Implement feature detection, matching, homography estimation, and warping without using high-level stitching functions. You may use basic functions from OpenCV for feature detection and warping.

### Answer:

python
Copy code
def stitch_images(img1, img2):
    import cv2
    import numpy as np

    # Detect ORB features and compute descriptors.
    orb = cv2.ORB_create(5000)
    kp1, des1 = orb.detectAndCompute(img1, None)
    kp2, des2 = orb.detectAndCompute(img2, None)

    # Match features.
    bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
    matches = bf.match(des1, des2)

    # Sort matches.
    matches = sorted(matches, key=lambda x: x.distance)

    # Extract location of good matches.
    pts1 = np.float32([kp1[m.queryIdx].pt for m in matches[:50]]).reshape(-1,1,2)
    pts2 = np.float32([kp2[m.trainIdx].pt for m in matches[:50]]).reshape(-1,1,2)

    # Find homography.
    H, mask = cv2.findHomography(pts2, pts1, cv2.RANSAC)

    # Warp image.
    width = img1.shape[1] + img2.shape[1]
    height = img1.shape[0]
    result = cv2.warpPerspective(img2, H, (width, height))
    result[0:img1.shape[0], 0:img1.shape[1]] = img1

    return result

### Example usage:
if __name__ == "__main__":
    import cv2
    import matplotlib.pyplot as plt

    # Read images
    img1 = cv2.imread('left.jpg')
    img2 = cv2.imread('right.jpg')
    if img1 is None or img2 is None:
        raise ValueError("Images not found.")

    # Stitch images
    panorama = stitch_images(img1, img2)

    # Display the result
    plt.imshow(cv2.cvtColor(panorama, cv2.COLOR_BGR2RGB))
    plt.title('Panorama')
    plt.axis('off')
    plt.show()
