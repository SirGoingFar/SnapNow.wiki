# Overview

The **Picture Picker** is a fragment file that manages image capturing (using an in-app custom camera) and picture selection (via selecting picture from the Gallery)

The picture picker is designed to be inflated (like the regular fragment) into another Android Component, e.g. Activity or Fragment.

# How to use

Assuming that the picture picker will be hosted by fragment `PicturePickerTestFragment`, do the following:

1. Create an instance of class **PicturePickerOption** _[see below for more explanation]_ to customize the view and behavior of the picture picker. For example:
```kotlin
     val picturePickerOption = PicturePickerOption(
                 promptText = "Snap the customer and position the head between the box",
                 showCaptureFrame = true)
```

2. Make **PicturePickerTestFragment** class implement interface **PicturePickerCallback** _[see below for more explanation]_

3. Create a new instance of **PicturePickerFragment** (inside `PicturePickerTestFragment#onCreateView`) by passing the created instances in 1. and 2. above to the newInstance() function of the PicturePickerFragment class. For example:

```kotlin
     val picturePicker = PicturePickerFragment.newInstance(this, picturePickerOption)
```
**NB: 'picturePicker' object can be promoted to a class variable for some use cases of the picture picker.**

4. Inflate the **picturePicker** fragment instance into the fragment container (usually, a FrameLayout or FragmentContainer) prepared by **fragment_picture_picker_test.xml** inside `PicturePickerTestFragment#onCreateView` (see `appendix I` for the complete content in the XML file). For example:

```kotlin
     childFragmentManager.beginTransaction()
                .replace(R.id.container, picturePicker)
                .commit()
```
See more in `appendix II`.

**RECOMMENDATION: `DO NOT` add this fragment transaction to the transaction backstack.**

At this point, you should be able to interact with the Picture Picker UI.

# More on 'PicturePickerOption'
The PicturePickerOption class specifies the customization properties for the picture picker interface and behavior.
The class has the following fields:

* ### promptText (String | Nullable | Default is NULL)
This field holds the directive text that is shown on the camera surface. It is often mean for passing information. From the example above, "Snap the customer and position the head between the box" is the prompt text.

* ### promptTextColor (Int | Non-Nullable | Default is #FFFFFF)
This field holds the text color for the prompt text.

* ### backgroundColor (Int | Non-Nullable | Default is #223856)
This is the field that holds the value of the background color for the camera surface. This background is shown pending when the Camera permission is granted.

* ### showCaptureFrame (Boolean | Non-Nullable | Default is false)
This field specifies whether the focus frame is shown on the camera surface or not.

* ### enableAutoUpload (Boolean | Non-Nullable | Default is false)
This field specifies if the picture upload process [to MediaService] be initiated automatically, immediately an image is captured (using the camera) or an image is selected from the Gallery.
When it is `true`, the captured/selected image is uploaded automatically to MediaService else the picker awaits a manual trigger to initiate the upload process. The manual trigger is achieved by a call to `PicturePickerFragment#uploadPictureToMediaService`.

* ### enableGallerySelection (Boolean | Non-Nullable | Default is false)
This field specifies if the picture picker should allow the option to select an image from the gallery. When it is `false`, the `Pick from Gallery` icon is not shown on the picker.

* ### enableSelfie (Boolean | Non-Nullable | Default is true)
This field specifies if the picture picker should allow the option to switch between the front and back camera views. When it is `false`, the `Rotate Camera View` icon is not shown on the picker.

# More on 'PicturePickerCallback'
The interface functions are:

* ### fun onPermissionDenied(permission: String)
This callback function is triggered if any of the needed permissions `(CAMERA and READ_EXTERNAL_STORAGE)` is denied. Argument `permission` is the permission description string for the permission that is denied.

* ### fun onPictureTaken(isPictureAvailable: Boolean, bitmap: Bitmap)
This callback function is triggered immediately an image is captured (using the camera) or selected from the Gallery. The `bitmap` object is the Bitmap format of the captured/selected picture.

* ### fun onPictureCancelled()
This callback function is triggered when the captured/selected image is discarded/cancelled using the cancel button on the picture picker.

* ### fun onNoPictureSelected()
This callback function is triggered when the `Save Picture` is clicked but no picture is snapped or selected yet.

* ### fun onUploadStarted()
This callback function is triggered when the captured/selected image is about to be uploaded to MediaService.

* ### fun onPictureUploadSuccessful(pictureId: String, bitmap: Bitmap)
This callback function is triggered when the selected/captured image is successfully uploaded to MediaService.
The parameters `pictureId` is the MediaService unique Id for the uploaded picture and `bitmap` is the Bitmap format of the uploaded picture.

* ### fun onPictureUploadFailure()
This callback function is triggered if the image upload process to MediaService failed.

# More on 'Picture Picker'
For the following reasons, some functions of `PicturePickerFragment` are exposed.

* ### fun chooseFromGallery()
This function is exposed to the picture picker host (e.g. `PicturePickerTestFragment`) so as to be able to initiate the process for gallery picture selection.

* ### fun uploadPictureToMediaService()
This function is exposed to the picture picker host (e.g. `PicturePickerTestFragment`) so that the host will be able to trigger a manual image upload to MediaService.

**NB: This functions can be called on the `picturePicker` object instantiated earlier.
These use cases are the reasons why the `picturePicker` object is promoted to be a class variable.**



# ................... THE END.....................

### APPENDIX I (fragment_picture_picker_test.xml)
```xml
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/lightGrey">

    <!-- Add Other Views -->


    <!-- Picture Picker Fragment container -->
    <FrameLayout
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginBottom="70dp"
        android:background="@color/white" />


    <!-- Add Other Views -->

    <ai.kudi.dip.library.button.KudiButton
        android:id="@+id/btn_continue"
        style="@style/KudiButton"
        android:layout_width="200dp"
        android:layout_height="50dp"
        android:layout_marginEnd="20dp"
        android:text="Continue"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/container" />

    <TextView
        android:id="@+id/tv_pick_from_gallery"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="20dp"
        android:drawableStart="@drawable/ic_gallery"
        android:drawablePadding="10dp"
        android:padding="10dp"
        android:text="Pick from Gallery"
        android:textColor="#0F8CFF"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/container" />

</androidx.constraintlayout.widget.ConstraintLayout>

```

### APPENDIX II (PicturePickerTestFragment.kt)
```kotlin
package ai.kudi.agent.picture_picker.ui

import ai.kudi.agent.R
import ai.kudi.agent.picture_picker.domains.models.PicturePickerOption
import ai.kudi.agent.picture_picker.views.PicturePickerCallback
import android.Manifest
import android.graphics.Bitmap
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.Toast
import androidx.fragment.app.Fragment
import kotlinx.android.synthetic.main.fragment_test.*

/**
 *
 *
 * Author = {
 *
 * 'name' : 'Olanrewaju E. Akintunde <eaolanrewaju@gmail.com>',
 * 'date' : '27-October-2019',
 *
 * }
 *
 * */
class PicturePickerTestFragment : Fragment(), PicturePickerCallback {

    private var picturePicker: PicturePickerFragment? = null

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?,
                              savedInstanceState: Bundle?): View? {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragment_test, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        val option = PicturePickerOption(
                "Snap the customer and position the head between the box",
                showCaptureFrame = true)

        picturePicker = PicturePickerFragment.newInstance(this, option)

        childFragmentManager.beginTransaction()
                .replace(R.id.container, picturePicker!!)
                .commit()

        btn_continue.setOnClickListener {
            uploadImage()
        }

        tv_pick_from_gallery.setOnClickListener {
            picturePicker!!.chooseFromGallery()
        }

    }

    private fun uploadImage() {
        picturePicker!!.uploadPictureToMediaService()
    }

    //Camera Action Callback Functions
    override fun onPictureTaken(isPictureAvailable: Boolean, bitmap: Bitmap) {
        toast("Picture taken")
    }

    override fun onPictureCancelled() {
        toast("Picture cancelled")
    }

    override fun onPermissionDenied(permission: String) {
        toast("Permission denied: $permission")
        if (permission == Manifest.permission.CAMERA) {
            //Todo: Do something ---> Camera Permission denied
        } else if (permission == Manifest.permission.READ_EXTERNAL_STORAGE) {
            //Todo: Do something ---> Read external storage Permission denied
        }
    }

    override fun onUploadStarted() {
        toast("Picture upload started")
        toggleActionBtn()
    }

    override fun onPictureUploadSuccessful(pictureId: String, bitmap: Bitmap) {
        toast("Picture upload successful: $pictureId")
        toggleActionBtn(true)
    }

    override fun onPictureUploadFailure() {
        toast("Picture upload failed")
        toggleActionBtn(true)
    }

    fun toast(text: String) {
        Toast.makeText(context!!, text, Toast.LENGTH_SHORT).show()
    }

    fun toggleActionBtn(enable: Boolean = false) {

        if (enable)
            btn_continue.hideLoader()
        else
            btn_continue.showLoader()

        btn_continue.isEnabled = enable
        tv_pick_from_gallery.isEnabled = enable
    }

    companion object {
        fun newInstance() = PicturePickerTestFragment()
    }
}

```