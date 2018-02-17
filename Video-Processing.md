# Video Processing

The video processing project allows for object detection and tracking, with message sending capabilities.

## Out of the Box Behaviour

Out of the box the Video Processing package comes with:

- Ability to read local video files
- Ability to read a webcam in realtime
- Person Tracking with Haar Cascades
- Car Tracking with Haar Cascades
- Message sending to Apache Kafka
- Ability to output annotated video to screen

## How to Run Out of the Box Setup

To run the out of the box setup you can simply clone the Video Processing project and run the run.py file. For a list of the available commands you can execute python run.py -h.
Out of the Box Behaviour allows you to detect people and cars within your chosen video stream and, if switched on, send the tracking information to Apache Kafka.

## How to Build You're Own Pipeline

To develop you're own pipeline you simply need to make you're own VideoPipeline.
An example of an existing pipeline can be found in the run.py file.

You use a simple VideoPipelineBuilder to create the different stages in you're pipeline.
You then pass the built pipeline to the start application function which will run it, though you can run it yourself if you wish.

```python

    PIPELINE = VideoPipelineBuilder(LocalFileVideoSource("file_location_example"))\
            .with_frame_processing_stage(ResizeFrameProcessor(width=500, height=500))\
            .with_video_processing_stage(Tracker([
                    PersonDetector(),
                    CarDetector(
                        car_cascade_src="video_processing/detection_models/car_cascade.xml")]))\
            .with_video_output_stage(LocalDisplayVideoOutput())\
            .with_processing_stopping_criteria(QuitButtonPressedStoppingCriteria())\
            .build()

    start_application(PIPELINE)
```

- In the above pipeline you can see that we use a local video file to use as the pipelines source.
- We then add a frame processing stage, which manipulates each frame, allowing for more accurate/faster video processing. In this case we resize each frame to 500px, 500px.
- You can then see we add a Tracker as a processing stage. Each processing stage is responsible for building up locations of objects within the video stream. This tracker wraps a PersonDetector and CarDetector and is able to assign identities to objects detected by these detectors. However, if you do not require tracking you pass a PersonDetector or CarDetector by itself to this builder function.
- After this you can see we add an output stage to the pipeline which will display each processed frame, with boxes around detected objects, to the local display of the machine running the pipeline.
- Finally, we enable the ability to stop the pipeline early by clicking the quit button (q key).

Hopefully, through this small example you can see how we build a video processing pipeline cleanly.

## How to Extend You're Own Video Processing Pipeline

All stages within the building of a pipeline work on generic interfaces. For instance, the Person Detector extends Detector which means you can build you're own Detector and then pass this to the with_video_processing_stage function call.

```python

    class NewCustomDetector(Detector):
    """
    A new custom detector
    """

        def detect(self, frame: ndarray) -> List[BoundingBox]:
            raise NotImplementedError
```

```python

   PIPELINE = VideoPipelineBuilder(LocalFileVideoSource("file_location_example"))\
            .with_frame_processing_stage(ResizeFrameProcessor(width=500, height=500))\
            .with_video_processing_stage(NewCustomDetector())\
            .build()
```

As you can see this allows for any processing stage to be added to the pipeline that you require for your own use cases.
This pattern holds true for all builders, and you should explore the code base for what functionality comes out of the box and what you will need to implement yourself if you have specific use case requirements.