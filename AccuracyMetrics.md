Accuracy metrics
-----------------

|Task|Dataset|Accuracy|
|----|-------|--------|
|**Image classification**|[ImageNet][ImageNet]|top-1|\
|                        |                    |top-5|
|**Object detection**|[PASCAL VOC 2012][PASCALVOC]|Mean Average Precision (mAP)|\
|                    |[MS COCO][MSCOCO]           |COCO Precision|
|**Semantic segmentation**|[PASCAL VOC 2012][PASCALVOC]|Mean Intersection over Union (mIoU)|
|**Instance segmentation**|[MS COCO][MSCOCO]|COCO Origin Precision|\
|                         |                 |COCO Origin Segmentation Precision|


<table>
  <tr>
    <th>Task</th>
    <th>Dataset</th>
    <th>Accuracy</th>
  </tr>
  <tr>
    <td rowspan="2">Image classification</td>
    <td rowspan="2">ImageNet</td>
    <td>top-1</td>
  </tr>
  <tr>
    <td>top-5</td>
  </tr>
  <tr>
    <td rowspan="2">Object detection</td>
    <td>PASCAL VOC 2012</td>
    <td>Mean Average Precision (mAP)</td>
  </tr>
  <tr>
    <td>MS COCO</td>
    <td>COCO Precision</td>
  </tr>
  <tr>
    <td>Semantic segmentation</td>
    <td>PASCAL VOC 2012</td>
    <td>Mean Intersection over Union (mIoU)</td>
  </tr>
  <tr>
    <td rowspan="2">Instance segmentation</td>
    <td rowspan="2">MS COCO</td>
    <td>COCO Origin Precision</td>
  </tr>
  <tr>
    <td>COCO Origin Segmentation Precision</td>
  </tr>
</table>

<!-- LINKS -->
[ImageNet]: https://www.image-net.org
[MSCOCO]: http://cocodataset.org/#home
[PASCALVOC]: http://host.robots.ox.ac.uk/pascal/VOC
