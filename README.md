# Ex.No: 4 – DEVELOP A SIMPLE APPLICATION TO DISPLAY THE AVAILABLE SENSORS IN ANDROID MOBILE DEVICES USING SENSOR MANAGER IN ANDROID STUDIO

## AIM:

To develop a sensor application using the Sensor Manager class to identify and get the list of available sensors on an Android mobile device in Android Studio.

## EQUIPMENTS REQUIRED:

- Android Studio (Minimum required Giraffe)
- Android Mobile Device

## ALGORITHM:

**Step 1:** Open Android Studio and click on File → New → New Project.

**Step 2:** Enter the Application name as `Sensor` and click Next.

**Step 3:** Select the required Minimum SDK and click Next.

**Step 4:** Select Empty Views Activity and click Finish.

**Step 5:** Design the layout in `activity_main.xml` using TextViews to display the sensor count and sensor details.

**Step 6:** Open `MainActivity.java` and perform the following operations:
- Create an object for the SensorManager class.
- Initialize the TextViews using `findViewById()`.
- Access the sensor service using `getSystemService()`.
- Retrieve all available sensors using `getSensorList(Sensor.TYPE_ALL)`.
- Display the total number and details of available sensors.

**Step 7:** Save and run the application on an Android mobile device.

## PROGRAM:

### 1. activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="20dp">

        <TextView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="AVAILABLE SENSORS"
            android:textSize="24sp"
            android:textStyle="bold"
            android:gravity="center"
            android:padding="16dp" />

        <TextView
            android:id="@+id/txtCount"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="18sp"
            android:textStyle="bold"
            android:padding="10dp" />

        <TextView
            android:id="@+id/txtSensors"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="16sp"
            android:padding="10dp" />

    </LinearLayout>
</ScrollView>
```

### 2. MainActivity.java

```java
/*
Program to display the available sensors
in Android mobile devices using Sensor Manager.

Developed by: Khamalraaj S.
Register Number: 212224230122
*/
```
```java
package com.example.sensor;

import android.app.Activity;
import android.os.Bundle;
import android.content.Context;
import android.hardware.Sensor;
import android.hardware.SensorManager;
import android.widget.TextView;

import java.util.List;

public class MainActivity extends Activity {

    TextView txtCount, txtSensors;
    SensorManager sensorManager;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        txtCount = findViewById(R.id.txtCount);
        txtSensors = findViewById(R.id.txtSensors);

        sensorManager = (SensorManager)
                getSystemService(Context.SENSOR_SERVICE);

        List<Sensor> sensorList =
                sensorManager.getSensorList(Sensor.TYPE_ALL);

        txtCount.setText(
                "Total Available Sensors: " + sensorList.size()
        );

        StringBuilder details = new StringBuilder();

        for (Sensor sensor : sensorList) {
            details.append("Sensor Name: ")
                    .append(sensor.getName())
                    .append("\nVendor: ")
                    .append(sensor.getVendor())
                    .append("\nVersion: ")
                    .append(sensor.getVersion())
                    .append("\n\n");
        }

        if (sensorList.isEmpty()) {
            details.append("No sensors available.");
        }

        txtSensors.setText(details.toString());
    }
}
```

## OUTPUT:

The application displays the total number of available sensors along with their names, vendors and versions.

**Sample Output:**

<img width="722" height="1600" alt="image" src="https://github.com/user-attachments/assets/4b99a150-b578-4add-9792-05614e0ac589" />


## RESULT:

Thus, a simple Android application to display the available sensors in Android mobile devices using Sensor Manager in Android Studio was developed and executed successfully.
