# SENTINEL Data Pull

This repository contains a code sample for pulling data from SENTINEL-2 and generating a median NDVI value per-pixel for an area of interest.

## Setup
- Create a virtual environment with the method of your choosing (pip, uv, etc) and install dependencies listed in `requirements.txt`
- Create a `.env` file with your copernicus credentials (see `.env.example` for format)
- Define an area of interest and generate a bounding box from which Sentinel-2 tiles will be pulled
- Set Sentinel-2 attributes - tile clound % maximum, date range

## Download all .tiff files that cover the area of interest
- Review downloaded contents
- Extract only the bands needed to calculate NDVI (Red and NIR)
- Remove unused content to save space

## Calculate NDVI and mosaic adjacent tiles from the same date
- Clip outputs to the same bounding box shape to prepare for next step

## Stack NDVI mosaics and select the median value from the stack
- Simple visualization to check output


## Sample Area of Interest
- Alligator River National Wildlife Refuge is a park on the Albermarle-Pamlico peninsula with high rates of tree mortality that is currently being investigated
