# Lab 5: Edge Detection and Segmentation

## Learning outcomes
* Relate edges to high-frequency components.
* Apply gradient-based and zero-crossing operators.
* Perform automatic thresholding (Otsu) and simple segmentation.

---

## 1) Basic derivative filters (Sobel, Prewitt)

**Code snippet:**
edges_sobel = edge(I,'Sobel');
edges_prewitt = edge(I,'Prewitt');
figure; montage({edges_sobel, edges_prewitt},'Size',[1 2]);
title('Sobel | Prewitt edges');

yaml
Copiar código

**Explanation:**
The Sobel and Prewitt operators compute image gradients using small convolution masks.  
Both highlight regions with strong intensity changes, corresponding to image edges.  
* Sobel * gives slightly stronger edge responses.  
* Prewitt * is simpler and less sensitive to noise.

**Image shown:** Sobel vs Prewitt edge detection results (included in the repository).

---

## 2) Canny detector (multi-stage)

**Code snippet:**
edges_canny = edge(I,'Canny',[0.05 0.2]);
figure; imshow(edges_canny); title('Canny edges');

yaml
Copiar código

**Explanation:**
The *Canny detector* uses Gaussian smoothing, gradient magnitude computation, and hysteresis thresholding to produce thin and connected edges.  
It is more robust to noise and typically produces the cleanest edge map.

**Image shown:** Canny edge detection result (included in the repository).

---

## 3) Laplacian of Gaussian (LoG)

**Code snippet:**
edges_log = edge(I,'log');
figure; imshow(edges_log); title('Laplacian of Gaussian edges');

yaml
Copiar código

**Explanation:**
The *Laplacian of Gaussian (LoG)* method first smooths the image with a Gaussian filter, then applies the Laplacian operator to detect zero-crossings.  
This approach highlights fine details but can also increase sensitivity to small intensity variations.

**Image shown:** Laplacian of Gaussian edge result (included in the repository).

---

## 4) Edge map → segmentation (Otsu threshold)

**Code snippet:**
level = graythresh(I); % Otsu method
BW = imbinarize(I,level);
figure; montage({I,BW},'Size',[1 2]);
title('Original | Otsu threshold binary mask');

yaml
Copiar código

**Explanation:**
* Otsu's method * performs automatic thresholding based on histogram analysis.  
It finds an intensity threshold that minimizes the variance within each region (foreground and background).  
This step produces a binary mask useful for segmentation.

**Image shown:** Original image vs Otsu binary mask (included in the repository).

---

## 5) Label and visualize regions

**Code snippet:**
[L,num] = bwlabel(BW);
RGB = label2rgb(L);
figure; imshow(RGB); title(['Labeled regions: ',num2str(num)]);

pgsql
Copiar código

**Explanation:**
The binary mask is labeled into connected regions using *bwlabel*, and each region is visualized in a different color using *label2rgb*.  
This process segments the image into distinct areas.

**Image shown:** Labeled regions with random colors (included in the repository).

---

## 6) Reflections

**Which operator gives the thinnest, cleanest edges?**  
The *Canny* operator produces the thinnest and most continuous edges due to its multi-stage processing and hysteresis thresholding.

**Why does Canny outperform simple gradient filters?**  
Canny combines Gaussian smoothing (to reduce noise) and gradient-based edge detection with double thresholding, allowing it to preserve edges while discarding noise responses.

**How does Otsu relate to histogram-based thresholding?**  
Otsu analyzes the image histogram to find an optimal threshold that separates pixels into two classes by minimizing intra-class variance.  
It is an automated, data-driven version of manual histogram thresholding.
