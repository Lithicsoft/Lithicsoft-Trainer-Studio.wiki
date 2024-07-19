An image classification model allows you to classify input images into labels. There are many applications with this type of model, such as garbage classification, animal classification, object classification, etc.\
So you can try training such a model to apply in your application with minimal coding skills.

## Creating a new project
First, let's create an Image Classification project in Trainer Studio:

![image](https://github.com/user-attachments/assets/50458541-a72c-4832-bc67-747e31485ff5)

Here do the same steps as instructed [here](https://github.com/Lithicsoft/Lithicsoft-Trainer-Studio/wiki/(User)-Manage-projects-and-create-your-first-project) leaving a new project with `YourProjectName` as your project name (Feel free to change it to your liking), next select `CSharp` for the language (currently image classification is only CSharp support) and select `Image Classification` for the project type.

![image](https://github.com/user-attachments/assets/80d01e6e-3c9b-44df-b410-34f7a340c74f)

After creating the project, you will get the above window, now go to the `Prepare your data` tab

## Prepare your training data
### Dataset file
Could you prepare a zip file containing many folders, each folder corresponding to a label? Each folder/label contains many pictures related to it (e.g. dog pictures and cat pictures into 2 folders `dog` and `cat`).
Overall your zip file will look like this:
```
YourZipFile.zip
├── Label1
│   ├── 1.png
│   ├── a.jpg
│   ├── x.webp
│   └── ...
├── Label2
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   └── ...
└── ...
```

For example:
```
MyDataSet.zip
├── Cat
│   ├── cat1.png
│   ├── cat2.png
│   └── cat3.jpg
└── Dog
    ├── dog1.png
    ├── dog2.jpg
    └── dog3.webp
```

### Import your training data file
Once you have prepared your training data, you can use it, go to the `Prepare your data` tab in the project window, and the system will automatically prepare it for you, depending on data size, you may have to wait a few minutes:

![image](https://github.com/user-attachments/assets/04dfe9f2-4774-4ac0-b259-e332762477e5)

![image](https://github.com/user-attachments/assets/482902f8-e5fe-47ca-a289-37c3aa5755ea)

Note, that if your data is in the required structure, you can go to the next step, but it will notify you if the data does not match:

![image](https://github.com/user-attachments/assets/11b0f9b7-7877-4bcc-aaa9-9fad0c311923)

## Train your model
After completing the data creation, `Ready for train your model` will be notified and the `Train` button will become active on the `Train the model` tab, now make sure everything is okay before clicking it. When the `Train` button is pressed, the application will temporarily become unresponsive until the job is completed:

![image](https://github.com/user-attachments/assets/660e6b36-382a-4462-ad4d-71cae29603b4)

![image](https://github.com/user-attachments/assets/d2e45725-5da2-498b-9ff3-f020eb7b82ad)

## Test your trained model
Go to the `Test trained model` tab to test your model if you want, or you can skip this step:

![image](https://github.com/user-attachments/assets/ff2cbc5d-2fdc-46cf-9c25-32860407ed56)

Press `Choose Image` to select the image you want the model to classify, as soon as you load the image it will start classifying, and the application will stop working within a few seconds to a few minutes depending on the model size of your image, then it will display the classification label and work again:

![image](https://github.com/user-attachments/assets/d961a862-adfa-4c29-bd3b-67caac4bece3)

## Get the outputs/results
Once you have completed training, you can click to go to the `Use it in your app` tab, where the `Open output folder` button will open the outputs folder, which includes the necessary model files.
Below is the C# code that allows you to use it in your application:

![image](https://github.com/user-attachments/assets/6ef41855-ab77-4c99-ab54-c2994cf98400)

```cs
private MLContext mlContext;
private PredictionEngine<ImageData, ImagePrediction> predictionEngine;
mlContext = new MLContext();
DataViewSchema predictionPipelineSchema;
ITransformer predictionPipeline = mlContext.Model.Load($"model.zip", out predictionPipelineSchema);
predictionEngine = mlContext.Model.CreatePredictionEngine<ImageData, ImagePrediction>(predictionPipeline);
var imageData = new ImageData()
{
    ImagePath = "your_image_file_path.png"
};

var prediction = predictionEngine.Predict(imageData);
public class ImageData
{
    [LoadColumn(0)]
    public string ImagePath;

    [LoadColumn(1)]
    public string Label;
}

public class ImagePrediction : ImageData
{
    public float[] Score;

    public string PredictedLabelValue;
}
```
To use in your c# applications you need to install some required packages via Nuget:
+ Microsoft.ML
+ Microsoft.ML.ImageAnalytics

So you've finished training an image classification model without coding or artificial intelligence knowledge. However, you will have to have a little coding knowledge to use it in your application.