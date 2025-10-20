# PRACTICA DISEÑO DE CALCULADORA CON CONSTRAINT LAYOUT

>En esta práctica haremos en android studio un diseño de una calculadora con **constraint layout**.

## USAREMOS
- GitHub
- Markdown
- Android Studio

## IMÁGENES

### DISEÑO
![img.png](img.png)

### EJECUCIÓN 
![img_1.png](img_1.png)

## CODIGO ACTIVITY
```xml
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
xmlns:tools="http://schemas.android.com/tools"
android:id="@+id/main"
android:layout_width="match_parent"
android:layout_height="match_parent"
tools:context=".MainActivity">

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="409dp"
        android:layout_height="600dp"
        android:layout_marginStart="1dp"
        android:layout_marginEnd="1dp"
        android:backgroundTint="#A4A2A2"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent">

        <Button
            android:id="@+id/boton_resultado"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="225dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="@android:color/holo_green_light"
            android:text="@string/Resultado"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton_limpiar"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/boton0" />

        <Button
            android:id="@+id/boton_limpiar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="@android:color/holo_blue_light"
            android:text="@string/Limpiar"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/boton_resultado"
            app:layout_constraintTop_toBottomOf="@+id/boton_dividir" />

        <Button
            android:id="@+id/boton5"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número5"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton6"
            app:layout_constraintStart_toEndOf="@+id/boton4"
            app:layout_constraintTop_toBottomOf="@+id/boton2" />

        <Button
            android:id="@+id/boton6"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número6"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton_restar"
            app:layout_constraintStart_toEndOf="@+id/boton5"
            app:layout_constraintTop_toBottomOf="@+id/boton3" />

        <Button
            android:id="@+id/boton_restar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#A4A2A2"
            android:text="@string/Restar"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/boton6"
            app:layout_constraintTop_toBottomOf="@+id/boton_sumar" />

        <Button
            android:id="@+id/boton7"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número7"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton8"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/boton4" />

        <Button
            android:id="@+id/boton8"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número8"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton9"
            app:layout_constraintStart_toEndOf="@+id/boton7"
            app:layout_constraintTop_toBottomOf="@+id/boton5" />

        <Button
            android:id="@+id/boton9"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número9"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton_multiplicar"
            app:layout_constraintStart_toEndOf="@+id/boton8"
            app:layout_constraintTop_toBottomOf="@+id/boton6" />

        <Button
            android:id="@+id/boton_multiplicar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#A4A2A2"
            android:text="@string/Multiplicar"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/boton9"
            app:layout_constraintTop_toBottomOf="@+id/boton_restar" />

        <Button
            android:id="@+id/boton_coma"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Coma"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton0"
            app:layout_constraintHorizontal_bias="0.0"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/boton7" />

        <Button
            android:id="@+id/boton0"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="59dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número0"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton_dividir"
            app:layout_constraintStart_toEndOf="@+id/boton_coma"
            app:layout_constraintTop_toBottomOf="@+id/boton8" />

        <Button
            android:id="@+id/boton_dividir"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="59dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="#A4A2A2"
            android:text="@string/Dividir"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/boton0"
            app:layout_constraintTop_toBottomOf="@+id/boton_multiplicar" />

        <Button
            android:id="@+id/boton_sumar"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="100dp"
            android:layout_marginEnd="8dp"
            android:backgroundTint="#A4A2A2"
            android:text="@string/Sumar"
            android:textColor="@color/white"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/boton3"
            app:layout_constraintTop_toBottomOf="@+id/editTextText" />

        <Button
            android:id="@+id/boton4"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="3dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número4"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton5"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/boton1" />

        <Button
            android:id="@+id/boton3"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="100dp"
            android:layout_marginEnd="10dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número3"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton_sumar"
            app:layout_constraintStart_toEndOf="@+id/boton2"
            app:layout_constraintTop_toBottomOf="@+id/editTextText" />

        <Button
            android:id="@+id/boton2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="7dp"
            android:layout_marginTop="100dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número2"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton3"
            app:layout_constraintStart_toEndOf="@+id/boton1"
            app:layout_constraintTop_toBottomOf="@+id/editTextText" />

        <Button
            android:id="@+id/boton1"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginStart="10dp"
            android:layout_marginTop="100dp"
            android:layout_marginEnd="7dp"
            android:backgroundTint="#D3D3D3"
            android:text="@string/Número1"
            android:textColor="@color/black"
            android:textSize="17dp"
            android:textStyle="bold"
            app:cornerRadius="5dp"
            app:layout_constraintEnd_toStartOf="@+id/boton2"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@+id/editTextText" />

        <EditText
            android:id="@+id/editTextText"
            android:layout_width="407dp"
            android:layout_height="100dp"
            android:layout_marginStart="1dp"
            android:layout_marginTop="80dp"
            android:layout_marginEnd="1dp"
            android:ems="10"
            android:inputType="text"
            android:text="@string/Número0"
            android:textAlignment="textEnd"
            android:textStyle="bold"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent" />

    </androidx.constraintlayout.widget.ConstraintLayout>

    <TextView
        android:id="@+id/textView"
        android:layout_width="409dp"
        android:layout_height="131dp"
        android:layout_marginStart="1dp"
        android:layout_marginTop="1dp"
        android:layout_marginEnd="1dp"
        android:background="#3B83BD"
        android:gravity="center_vertical"
        android:text="@string/Calculadora"
        android:textColor="@color/white"
        android:textSize="30dp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

## STRING

```xml
<resources>
    <string name="app_name">calculadora</string>
    <string name="Número1">1</string>
    <string name="Número2">2</string>
    <string name="Número3">3</string>
    <string name="Número4">4</string>
    <string name="Número5">5</string>
    <string name="Número6">6</string>
    <string name="Número7">7</string>
    <string name="Número8">8</string>
    <string name="Número9">9</string>
    <string name="Sumar">+</string>
    <string name="Multiplicar">*</string>
    <string name="Restar">-</string>
    <string name="Dividir">/</string>
    <string name="Resultado">=</string>
    <string name="Coma">.</string>
    <string name="Limpiar">CLEAR</string>
    <string name="Calculadora">Calculator</string>
    <string name="Número0">0</string>
</resources>
```