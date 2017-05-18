Welcome to the EyeShopping wiki!

-------
### Harris corner detector

res/menu/pano.xml
```java
<itemandroid:id="@+id/action_harris" 
  android:orderInCategory="2" 
  android:title="@string/action_harris"> 
</item>
```

UPDATE <strong>onOptionsItemSelected()</strong> method
 (class : org.opencv.features2d.FeatureDetector)
1. We first convert the input image to grayscale and instantiate a matrix of the key 
points object:
```java
Mat greyImage=new Mat(); 
MatOfKeyPoint keyPoints=new MatOfKeyPoint(); 
Imgproc.cvtColor(sampledImage, greyImage, Imgproc.COLOR_RGB2GRAY);
```

2. We instantiate the feature detector of our choice using the FeatureDetector.create factory method and passing its ID:
```java
FeatureDetector detector = 
FeatureDetector.create(FeatureDetector.HARRIS);
```

3. Call the detect method using the following command:
```java
detector.detect(greyImgae,keyPoints);
```
The detect method is called to find the interest points with the following parameters:
A Mat object representing the input image 
A MatOfKeyPoint object to store the detected interest points 



```java
if(sampledImage==null) 
{  Context context = getApplicationContext();
  CharSequence text = "You need to load an image first!"; 
  int duration = Toast.LENGTH_SHORT;
  Toast toast = Toast.makeText(context, text, duration); 
  toast.show(); 
  return true; 
}      
Mat greyImage=new Mat(); 
MatOfKeyPoint keyPoints=new MatOfKeyPoint(); 
Imgproc.cvtColor(sampledImage, greyImage, Imgproc.COLOR_RGB2GRAY); 
      
FeatureDetector detector = FeatureDetector.create(FeatureDetector.HARRIS); 
detector.detect(greyImage, keyPoints);
Features2d.drawKeypoints(greyImage, keyPoints, greyImage);
displayImage(greyImage);
```

<strong>Working on the native part</strong>
1. Open <strong>Pano.cpp</strong> and add the following code; we will go through the code later:

```cpp
#include<jni.h> 
#include<opencv2/core/core.hpp> 
#include<opencv2/imgproc/imgproc.hpp> 
#include<opencv2/features2d/features2d.hpp> 
#include<vector>

extern"C" {
  JNIEXPORT void JNICALL 
Java_com_app3_pano_PanoActivity_FindHarrisCorners(JNIEnv*, jobject, 
jlong addrGray, jlong addrRgba) 
  { 
    cv::Mat& mGr  = *(cv::Mat*)addrGray; 
    cv::Mat& mRgb = *(cv::Mat*)addrRgba;
    cv::Mat dst_norm; 
    cv::Mat dst = cv::Mat::zeros(mGr.size(),CV_32FC1);
    //the size of the neighbor in which we will check 
    //the existence of a corner 
    int blockSize = 2; 
    //used for the Sobel kernel to detect edges before 
    //checking for corners 
    int apertureSize = 3; 
    // a free constant used in Harris mathematical formula 
    double k = 0.04;    
    //corners response threshold 
    float threshold=150;
    cv::cornerHarris( mGr, dst, blockSize, apertureSize, k, 
cv::BORDER_DEFAULT );
    cv::normalize( dst, dst_norm, 0, 255, cv::NORM_MINMAX, CV_32FC1, 
cv::Mat() );
    for( unsignedint i = 0; i < dst_norm.rows; i++ ) 
    { 
      float * row=dst_norm.ptr<float>(i); 
      for(int j=0;j<dst_norm.cols;j++) 
      { 
        if(row[j]>=threshold) 
        { 
          cv::circle(mRgb, cv::Point(j, i), 10, 
cv::Scalar(255,0,0,255)); 
        }
    } 
    } 
  } 
}
```
2. We declare a native method in the PanoActivity class so that we can call the native code later:

```java
public native void FindHarrisCorners(long matAddrGr, long matAddrRgba);
```

3. We build the native library and declare the native method in our activity, but when we 
try to call the native method, we receive _java.lang.UnsatisfiedLinkError_, because 
we haven’t loaded the native library yet. To do so, we change the 
<strong>onManagerConnected()</strong> method to load the native library after the OpenCV 
initialization:

```java
private BaseLoaderCallback mLoaderCallback = new 
BaseLoaderCallback(this) { 
  @Override 
  public void onManagerConnected(int status) { 
    switch (status) { 
      case LoaderCallbackInterface.SUCCESS: 
      { 
        Log.i(TAG, "OpenCV loaded successfully"); 
        // Load native library after(!) OpenCV initialization 
        System.loadLibrary("Pano"); 
      } break; 
      
      default: 
      { 
        super.onManagerConnected(status); 
      } break; 
    } 
  } 
};
```

4. Now, we are ready to use the native library using a menu item to trigger the native 
Harris corner detector.   So, open <strong>res/menu/pano.xml</strong> and add the following menu item:

```java
<itemandroid:id="@+id/action_nativeHarris" 
  android:orderInCategory="2" 
  android:title="@string/action_nativeHarris"> 
</item>
```

5. In PanoActivity, change <strong>onOptionsItemSelected()</strong> to handle the native case:

```java
else if(id==R.id.action_nativeHarris) 
{  if(sampledImage==null)
  { 
    Context context = getApplicationContext(); 
    CharSequence text = "You need to load an image first!"; 
    int duration = Toast.LENGTH_SHORT;
    Toast toast = Toast.makeText(context, text, duration);
    toast.show(); 
    return true; 
  } 
      
  Mat greyImage=new Mat(); 
  Imgproc.cvtColor(sampledImage, greyImage, Imgproc.COLOR_RGB2GRAY); 
  FindHarrisCorners(greyImage.getNativeObjAddr(),sampledImage.getNativeObjAddr());
  displayImage(sampledImage); 
}
```

