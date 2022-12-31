* **We can not only use neural networks to classify an object, but also detect an object**

# Object localization
* **Traning set contains:**\
  **labels** and **bounding boxes(containing bx(x-coordinate of the center point), by(y-coordinate of the center point), bh(height), bw(width))**\
 Example:\
 ![db0578be100adfb32893854389acc29](https://user-images.githubusercontent.com/78890300/210137325-ca5e0bcf-e85c-4c63-9a77-c02e19deb164.jpg)
* **The target label y:**\
 ![image](https://user-images.githubusercontent.com/78890300/210137891-8cca02c1-9077-4177-a45f-c00dcf1173a9.png)
* **loss(squared error):**\
 ![image](https://user-images.githubusercontent.com/78890300/210138260-07cf87ae-8e57-4281-98bc-61b0b0b764d1.png)

# Landmark detection
* **landmark:** only care about some specific points
* **establish a neural network with datasets(images and labels) and train it to find the specific points** such as the corners of the eyes, ...
* **application:** face detection, pose detection, computer graphics

# Object detection