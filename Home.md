Welcome to the ComfyUI_BaiKong_Node wiki!


## Get Color | 获取颜色

Get the colors palette from image

从图片中提取颜色，并对颜色进行处理。

![Workflow](https://github.com/user-attachments/assets/af267552-565b-4035-b03c-4d187c60014f)


## Image Random Layout | 图片随机布局

Extract black lines from path_image as a path, and randomly scatter batch images along this path.

输入一张白底黑线的图片作为 path_image，将 image_list 里的元素散布在这条路径上。

![ImageRandomLayout](https://github.com/user-attachments/assets/69e99b56-567f-41c9-a444-84e44befad15)


## Image Rect Layout ｜ 图片矩形布局

Find the bounding rectangle of black elements in the input image and place a suitable image from the image list within it.

在输入的白色背景图片中找到所有黑色元素的边界矩形，并将符合该矩形长宽比的图片等比缩放并居中放置其中。

![RectLayout](https://github.com/user-attachments/assets/4e172eb4-416a-4a25-95a5-803423c41864)


## Print Image | 打印图片

Send the input image to a printer for printing. Supports Windows and Mac systems.

（实验节点）将当前 input 的图片发送至打印机，支持 Mac 和 Windows

![PrintImage](https://github.com/user-attachments/assets/bf87b54d-ffd2-4b87-89b0-c0008a57429e)
