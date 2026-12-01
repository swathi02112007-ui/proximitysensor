# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: Swathi P N
Registeration Number : 212225230279
*/
```

## MainActivity.java

```
package com.example.proximitysensorapp;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity
        implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;

    private TextView tvDistance, tvStatus, tvRange;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvDistance = findViewById(R.id.tvDistance);
        tvStatus = findViewById(R.id.tvStatus);
        tvRange = findViewById(R.id.tvRange);

        // Get SensorManager
        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        // Get proximity sensor
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(
                    Sensor.TYPE_PROXIMITY);
        }

        // Check sensor availability
        if (proximitySensor == null) {
            tvDistance.setText("Sensor not available");
            tvStatus.setText("No Proximity Sensor Found");
            tvRange.setText("Maximum Range: -- cm");
        } else {
            tvRange.setText("Maximum Range: "
                    + proximitySensor.getMaximumRange() + " cm");

            tvStatus.setText("Sensor Ready");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (proximitySensor != null) {
            sensorManager.registerListener(
                    this,
                    proximitySensor,
                    SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();

        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {

        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {

            float distance = event.values[0];

            float maxRange = proximitySensor.getMaximumRange();

            // Display distance
            tvDistance.setText("Distance: " + distance + " cm");

            // Check near or far
            if (distance < maxRange) {

                tvStatus.setText("OBJECT IS NEAR");
                tvStatus.setTextColor(
                        getResources().getColor(android.R.color.holo_red_dark));

            } else {

                tvStatus.setText("OBJECT IS FAR");
                tvStatus.setTextColor(
                        getResources().getColor(android.R.color.holo_green_dark));
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not required
    }
}

```

## activity_java.xml

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp"
    android:background="#FFFFFF">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Proximity Distance Monitor"
        android:textSize="25sp"
        android:textStyle="bold"
        android:textColor="#000000"
        android:gravity="center"
        android:layout_marginBottom="40dp"/>

    <TextView
        android:id="@+id/tvDistance"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Distance: 0 cm"
        android:textSize="28sp"
        android:textStyle="bold"
        android:textColor="#1565C0"
        android:layout_marginBottom="25dp"/>

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Waiting for sensor data..."
        android:textSize="22sp"
        android:textStyle="bold"
        android:textColor="#000000"
        android:gravity="center"
        android:layout_marginBottom="25dp"/>

    <TextView
        android:id="@+id/tvRange"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Maximum Range: -- cm"
        android:textSize="18sp"
        android:textColor="#555555"/>

</LinearLayout>

```

## OUTPUT

## When object is near using Laptop Android Studio

<img width="1902" height="1018" alt="image" src="https://github.com/user-attachments/assets/4f7cc40c-e393-4754-9e00-5ba5326a7492" />

## When object is near using Laptop Android Studio

<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/7eba61ab-1a1b-4a3f-ab0a-c6edc41e047d" />

## When object is near using Android Phone

<img width="1913" height="838" alt="image" src="https://github.com/user-attachments/assets/d823f745-4339-4f2c-afbe-f56490216026" />

## When object is far using Android Phone

<img width="1912" height="858" alt="Screenshot 2026-12-01 104049" src="https://github.com/user-attachments/assets/5066d7dd-d28d-44f7-867d-f4cd46776173" />

## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
