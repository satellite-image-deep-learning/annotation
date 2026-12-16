<div align="center">
  <p>
    <a href="https://www.satellite-image-deep-learning.com/">
        <img src="logo.png" width="700">
    </a>
</p>
  <h2>Annotation of datasets for deep learning applied to satellite and aerial imagery.</h2>

# 👉 [satellite-image-deep-learning.com](https://www.satellite-image-deep-learning.com/) 👈
</div>

**[Usability](USABILITY.md)** · 🟢 Documented open-source workflow · 🟡 Setup, access or licensing caveat · 🔴 Confirmed blocker

An LLM reviewed documentation and source code without running the tools. Check the [assessment records](USABILITY.csv) for setup, GeoTIFF handling, coordinates, export formats and evidence. Guides are unmarked. [Adding a tool?](CONTRIBUTING.md)

## Contents
* [Introduction to annotation](#introduction-to-annotation)
* [Annotation formats](#annotation-formats)
* [GeoTIFF and map annotation](#geotiff-and-map-annotation)
* [Desktop annotation tools](#desktop-annotation-tools)
* [Local and self-hosted web tools](#local-and-self-hosted-web-tools)
* [Notebook tools](#notebook-tools)
* [Hosted services](#hosted-services)
* [Visualisation and conversion](#visualisation-and-conversion)

## Introduction to annotation

Choose a tool that can open your imagery, draw the shapes you need and export labels your training pipeline can read. Try a small scene first. Overlay the exported labels on the original raster to check alignment, especially after tiling or resizing.

* [Building an in-house platform with PostGIS and GeoJSON](https://medium.com/earthcube-stories/ai-products-and-remote-sensing-yes-it-is-hard-and-yes-you-need-a-good-infra-4b5d6cf822f1)
* Create your own annotation tool using [Bokeh Holoviews](https://examples.pyviz.org/ml_annotators/ml_annotators.html#ml-annotators-gallery-ml-annotators), [tkinter](https://github.com/matpalm/bnn#labelling), or see these dash examples for [object detection](https://github.com/plotly/dash-sample-apps/tree/main/apps/dash-image-annotation) and [segmentation](https://github.com/plotly/dash-sample-apps/tree/main/apps/dash-image-segmentation)

## Annotation formats

GeoJSON can store mapped features. Keep the source raster transform if you need to convert between map and pixel coordinates. A GeoJSON filename alone does not establish which coordinates a tool writes.

* Pascal VOC uses XML for labelled boxes.
* COCO JSON supports boxes, masks and keypoints.
* YOLO typically uses a text file per image. Check the expected layout for oriented bounding boxes (OBB).
* TensorFlow pipelines can read examples stored in TFRecord files.

See the [format directory](https://roboflow.com/formats) for more options.

## GeoTIFF and map annotation

Some editors open rasters directly. Others read cloud-optimised GeoTIFFs (COGs), load map tiles or require a separate tile server. See also [hosted services](#hosted-services).

* 🟢 [IRIS](https://github.com/asterisk-labs/iris) -> Browser-based, AI-assisted segmentation and labelling of multispectral satellite imagery and datacubes.
* 🟢 [label-tiles](https://github.com/noahgolmant/label-tiles) -> Label geospatial data with tile servers, download the underlying tile images for ML training and inference, and export labels in COCO annotation format or GeoJSON/GeoParquet.
* 🟢 [Labelme](https://github.com/wkentaro/labelme) -> Draw polygons on large multispectral GeoTIFFs in [Labelme v6](https://labelme.io/blog/labelme-v6). The [satellite demo](https://github.com/wkentaro/labelme-satellite-image-demo) converts pixel labels to GeoJSON.
* 🟢 [SAM Segmenter](https://github.com/Mohab666/SAM-geospatial-annotation-tool) -> Interactive SAM-based annotation tool for standard and geospatial imagery with point and box prompts, multi-class labels, undo history and exports including COCO, Pascal VOC and CSV.
* 🟢 [SCANEO](https://github.com/earthpulse/scaneo) -> Manage local labelling campaigns and export GeoJSON.
* 🟢 [SentinelLabel](https://github.com/msalehsaudi/SentinelLabel) -> Label Sentinel-2 imagery and export GeoPackage layers. [Project background](https://medium.com/@m.saleh.saudi/open-source-labeling-for-sentinel-2-why-i-built-sentinellabel-c9023eca7236)
* 🟢 [STACNotator](https://github.com/RAAPID-ORG/stacnotator) -> NASA Harvest's self-hosted platform for task-based annotation of geospatial imagery from STAC catalogues, using OpenLayers, TiTiler and PostGIS.
* 🟡 [cdse-tsbrowser](https://github.com/jonasViehweger/cdse-tsbrowser) -> Interpret satellite time series at sample points. · *Requires satellite service credentials.*
* 🟡 [Diffgram](https://github.com/diffgram/diffgram) -> Annotate [cloud-optimised GeoTIFFs](https://diffgram.readme.io/docs/geospatial-annotation-guide) and [stream training data to PyTorch and TensorFlow](https://medium.com/diffgram/stream-training-data-to-your-models-with-diffgram-f0f25f6688c5). · *Licence conditions depend on company size.*
* 🟡 [ds-annotate](https://github.com/developmentseed/ds-annotate) -> Draw on map tiles with magic wand and optional SAM assistance. · *SAM assistance needs a separate service.*
* 🟡 [geo-vision-labeler](https://github.com/microsoft/geo-vision-labeler) -> A flexible image labeling tool that uses a vision LLM to generate descriptions and classify images into user-defined categories. · *Example models require provider credentials.*
* 🟡 [LabCD](https://github.com/geoyee/LabCD/blob/master/README_EN.md) -> remote sensing change detection annotation tool · *Launch and save problems reported.*
* 🟡 [RSLabel](https://github.com/yonglinZ/RSLabel) -> Label remote sensing imagery and export VOC or COCO annotations. · *Setup targets Python 3.6.*
* 🟡 [satellite-imagery-labeling-tool](https://github.com/microsoft/satellite-imagery-labeling-tool) -> Trace vector features on tiled imagery and export GeoJSON. · *GeoTIFFs require a separate tile server.*
* 🟡 [Supervisely satellite, DTM and OSM apps](https://github.com/supervisely-ecosystem/slyosm) -> Download satellite and terrain layers and export mapped annotations to OSM XML. · *Requires a Supervisely workspace.*

## Desktop annotation tools

* 🟢 [digitalsreeni-image-annotator](https://github.com/bnsreenu/digitalsreeni-image-annotator) -> Annotate images in a Python desktop app and save COCO JSON.
* 🟢 [Image Annotator (IAODF)](https://github.com/mburges-cvl/WACV_IAODF) -> Interactive object annotation for aerial and satellite imagery using positive and negative box or point samples with RT-DETR.
* 🟡 [Deeplabel](https://github.com/jveitchmichaelis/deeplabel) -> Draw boxes or use Faster R-CNN and YOLOv4 predictions. · *Check platform and build compatibility.*
* 🟡 [Detection-Label-Tool](https://github.com/px39n/Detection-Label-Tool) -> Change detection and object annotation, uses PyQt · *No clear software licence.*
* 🟡 [image_sorter](https://github.com/clcr/image_sorter) -> A quick interface for sorting a folder of images into two other folders · *No clear software licence.*
* 🟡 [iSAGE](https://github.com/osmarluiz/iSAGE) -> Human-in-the-loop semantic segmentation framework for remote sensing imagery that iteratively trains models from sparse expert point annotations on prediction errors. · *Code uses a Creative Commons licence.*
* 🟡 [Label-Detect](https://github.com/Jakaria08/Label-Detect) -> Draw boxes and train detectors on satellite imagery. · *Legacy TensorFlow setup needs checking.*
* 🟡 [labelImg](https://github.com/tzutalin/labelImg) -> Draw axis-aligned boxes for object detection. · *Current Qt compatibility is unclear.*
* 🟡 [labelImg_OBB](https://github.com/heshameraqi/labelImg_OBB) -> Annotate oriented bounding boxes for YOLO. · *Current Qt compatibility is unclear.*
* 🟡 [RectLabel](https://rectlabel.com/) -> Draw boxes and masks offline on macOS. · *Continued use requires payment.*
* 🟡 [roLabelImg](https://github.com/cgvict/roLabelImg) -> Draw rotated rectangles and save XML labels. · *Setup relies on legacy PyQt4.*
* 🟡 [VoTT](https://github.com/Microsoft/VoTT) -> Label regions in images and videos with Microsoft’s desktop app. · *Current desktop compatibility is unclear.*

## Local and self-hosted web tools

* 🟢 [coco-annotator](https://github.com/jsbroks/coco-annotator) -> Web-based image segmentation tool for object detection, localization, and keypoints
* 🟢 [CVAT](https://github.com/cvat-ai/cvat) -> Annotate detection, segmentation and classification tasks in a local web app. [CVAT tutorial](https://blog.roboflow.com/cvat/)
* 🟢 [gradio_image_annotator](https://github.com/edgarGracia/gradio_image_annotator) -> A Gradio component that can be used to annotate images with bounding boxes.
* 🟢 [Label Studio](https://labelstud.io/) -> Label images locally, import model predictions and sync with storage buckets.
* 🟢 [UAIV-Labeler](https://github.com/JennyZhang0810/UAIV-Labeler) -> Metadata-aware annotation and review platform for UAV remote-sensing datasets, supporting boxes, rotated boxes, polygons, model-assisted labelling and common detection and segmentation exports.
* 🟡 [Alturos.ImageAnnotation](https://github.com/AlturosDestinations/Alturos.ImageAnnotation) -> Collaboratively label images in object storage for YOLO. · *Local setup requires separate storage services.*
* 🟡 [BMW-Labeltool-Lite](https://github.com/BMW-InnovationLab/BMW-Labeltool-Lite) -> bounding box annotator · *No clear software licence.*
* 🟡 [BOSC_toolbox](https://github.com/RicardDurall/BOSC_toolbox) -> Annotate aerial imagery with Segment Anything and FastSAM. · *No clear software licence.*
* 🟡 [bulk](https://github.com/koaning/bulk) -> Label groups of images using embeddings. · *Current widget compatibility is unclear.*
* 🟡 [dash_doodler](https://github.com/dbuscombe-usgs/dash_doodler) -> A web application built with plotly/dash for image segmentation with minimal supervision · *Setup targets Python 3.8.*
* 🟡 [Scalabel](https://github.com/scalabel/scalabel) -> supports 2D images and 3D point clouds · *Local image loading has reported issues.*
* 🟡 [Swipe-Labeler](https://github.com/spaceml-org/Swipe-Labeler) -> Classify images by swiping. · *No clear software licence.*
* 🟡 [Tator](https://github.com/stephansturges/Tator) -> Yolo annotation tool with CLIP and SAM on the backend to auto-annotate · *Application licence is unclear.*

## Notebook tools

* 🟡 [Flood-Annotation-Tool](https://github.com/saugatadhikari/Flood-Annotation-Tool) -> Mark flooded and dry areas in Jupyter notebooks. · *No clear software licence.*
* 🟡 [ipyannotations](https://github.com/janfreyberg/ipyannotations) -> Draw and edit boxes in Jupyter. · *Image annotation controls have reported issues.*
* 🟡 [pigeonXT](https://github.com/dennisbakhuis/pigeonXT) -> create custom image classification annotators within Jupyter notebooks · *Installation issues reported on Python 3.11+.*
* 🟡 [PyLabel](https://github.com/pylabel-project/pylabel) -> Convert detection labels and review boxes in Jupyter. · *Notebook widget compatibility is unclear.*
* 🟡 [TensorFlow Colab annotation utility](https://github.com/tensorflow/models/blob/6a55ecdea7afda51f9dc42dc17104bd6444395d9/research/object_detection/utils/colab_utils.py#L384) -> Draw boxes in Google Colab. [Notebook example](https://github.com/yasserius/tf2-object-detection-api#label-images-in-colab) · *Colab runtime requires Google sign-in.*

## Hosted services

* 🟡 [Encord](https://encord.com/) -> Label satellite imagery, including SAR, in a hosted editor. · *Encord recommends converting imagery before upload.*
* 🟡 [Groundwork](https://element84.com/groundwork/) -> Label aerial imagery and export GeoJSON with a STAC catalogue. · *Requires a Groundwork account.*
* 🟡 [Kili](https://kili-technology.com/) -> Annotate multilayer geospatial assets including cloud-optimised GeoTIFFs. · *Requires Kili workspace access.*
* 🟡 [Labelbox](https://labelbox.com/) -> Annotate GeoTIFFs and tiled imagery in a hosted editor. · *Requires Labelbox workspace access.*
* 🟡 [Roboflow](https://roboflow.com/robincole) -> Annotate, convert and manage datasets. [Training on aerial imagery](https://blog.roboflow.com/how-to-use-roboflow-with-aerial-imagery/) · *Requires a Roboflow account.*
* 🟡 [Supervisely](https://docs.supervisely.com/use-cases/geospatial/geospatial-data) -> Work with satellite imagery, terrain and OpenStreetMap vectors. · *Requires a Supervisely workspace.*

## Visualisation and conversion

* 🟢 [FiftyOne](https://github.com/voxel51/fiftyone) -> Inspect labels and predictions on GeoTIFFs and explore [similar images using Qdrant](https://medium.com/voxel51/nearest-neighbor-embeddings-search-with-qdrant-and-fiftyone-adc9aa01b6db).
* 🟢 [Globox](https://github.com/laclouis5/ObjectDetectionEval) -> Convert detection datasets across VOC, COCO and YOLO formats. Formerly ObjectDetectionEval.
* 🟢 [labelme2coco](https://github.com/fcakyon/labelme2coco) -> Converts LabelMe JSON format into COCO object detection and instance segmentation format.
* 🟢 [Pascal VOC BBox Viewer](https://github.com/zchrissirhcz/imageset-viewer) -> Display Pascal VOC boxes over their source images.
* 🟢 [pybboxes](https://github.com/devrimcavusoglu/pybboxes) -> Convert bounding boxes and calculate overlaps.
* 🟢 [rebox](https://github.com/tensorturtle/rebox) -> Easily convert between bounding box annotation formats
* 🟡 [COCO-Assistant](https://github.com/ashnair1/COCO-Assistant) -> Merge COCO datasets, remove categories and inspect statistics. · *Use source install due to packaging issues.*
* 🟡 [CVAT images validator](https://github.com/developmentseed/cvat-images-validator) -> Review detection boxes from CVAT XML exports. · *Requires a URL-accessible CVAT XML dump.*
* 🟡 [Dataset-Converters](https://github.com/ISSResearch/Dataset-Converters) -> a conversion toolset between different object detection and instance segmentation annotation formats · *Requires legacy OpenCV 3.*
* 🟡 [label-studio-converter](https://github.com/heartexlabs/label-studio-converter) -> Convert Label Studio annotations to COCO, YOLO or CSV. · *Converter moved to Label Studio SDK.*
* 🟡 [LabelMeYoloConverter](https://github.com/ivder/LabelMeYoloConverter) -> Convert LabelMe Annotation Tool JSON format to YOLO text file format · *No clear software licence.*
* 🟡 [mask-to-polygons](https://github.com/azavea/mask-to-polygons) -> Routines for extracting and working with polygons from semantic segmentation masks · *Docker setup targets obsolete runtimes.*
* 🟡 [voc2coco](https://github.com/yukkyo/voc2coco) -> Convert Pascal VOC XML files to COCO JSON. · *Setup omits the tqdm dependency.*
