====== Layouts ======

Un Layout es un contenedor que contiene una o mas vistas (View) dentro de una Actividad (Activity). Se los define haciendo clic derecho en la carpeta layout ''File > new > Layout Resource File'', Posteriormente, se puede editar tanto en el editor XML como de manera visual.

===== Tipos de Layouts =====

El comportamiento y la posición de las vistas que contiene un Layout puede ser de diferentes tipos:
  * LinearLayout, Coloca las vistas en una fila o columna de manera lineal, ya sea horizontal o verticalmente.
  * FrameLayout, Coloca las vistas en capas una encima de otra, lo que es útil para superponer elementos.
  * RelativeLayout, Permite posicionar las vistas de acuerdo con las relaciones entre ellas o con los límites del contenedor padre.
  * TableLayout, Organiza las vistas en filas y columnas, similar a una tabla HTML.
  * ConstraintLayout, Funciona en base a restricciones para definir las relaciones de una vista a otra.
  * <del>GridLayout</del> 
  * <del>AbsoluteLayout</del>


==== LinearLayout ====
<figure>
{{:materias:tecnologias-emergentes:unidad_1:pasted:20240305-005725.png?600}}
</figure>
<code xml>
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="16dp"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/button6"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Button" />

    <Button
        android:id="@+id/button7"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"


        android:text="Button" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center_horizontal"
        android:orientation="horizontal">

        <Button
            android:id="@+id/button4"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="top"
            android:text="Button" />

        <Button
            android:id="@+id/button9"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="Button" />

        <Button
            android:id="@+id/button5"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="bottom"
            android:text="Button" />
    </LinearLayout>

</LinearLayout>
</code>

{{:materias:tecnologias-emergentes:unidad_1:pasted:20240305-013552.png?600}}

==== ConstraintLayout ====
Permite crear diseños complejos en base a 4 reglas, al menos 2 obligatorias:
  * Restricción por Arriba: layout_constraintTop_*
  * Restricción por debajo: layout_constraintBottom_*
  * Restrición por la Izquierda: layout_constraintStart_*
  * Restricción por la derecha: **layout_constraintEnd_***







==== Laboratorio Nro.1  ====
=== Objetivo ===
Al completar este laboratorio, el participante tendrá una comprensión fundamental del proceso de creación de un proyecto en Android Studio, así como la capacidad de crear una aplicación con múltiples Activities, uso del Layout LinearLayout y agregar funcionalidades de síntesis de voz mediante la librería Text to Speech, la práctica será realizado en el lenguaje kotlin y java.

== Instrucciones ==

Crear un proyecto nuevo con el SDK Mínimo 21 (5.0 Lolipop) en Android Studio o el que se encuentre disponible con 4 Activityes en kotlin o Java (Capturas.pdf)
  * Inicio (MainActivity)
  * Crear cuenta
  * Perfil
  * Texto a voz

https://www.figma.com/file/fqBtgPR5MCDSt3xFbCg0Al/Lab1?type=design&node-id=0-1&mode=design&t=ohs1wXecK5lP4xMk-0

<code xml>
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context=".MainActivity" >

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:scaleType="center"
        
        android:src="@drawable/background0" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_weight="5"
        android:gravity="center"
        android:padding="16dp"
        android:orientation="horizontal">

        <Button
            android:id="@+id/button"
            style="@style/Widget.Material3.Button.IconButton.Outlined"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Accreder" />

        <Button
            android:id="@+id/button2"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Crear cuenta" />
    </LinearLayout>
</LinearLayout>
</code>



