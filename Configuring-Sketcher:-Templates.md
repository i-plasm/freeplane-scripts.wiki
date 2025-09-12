## Configuring Sketcher: Templates

**IMPORTANT: The [standalone](https://github.com/i-plasm/freeplane-scripts/blob/main/src/scripts/sketcher.groovy) Sketcher script is now superseded by the Sketcher service bundle within IntelliFlow - an intelligent service-provider menu for Freeplane -. Any updates and maintainance will go toward the Sketcher IntelliFlow service bundle. Get IntelliFlow here: https://github.com/i-plasm/freeplane-scripts/wiki/IntelliFlow-Updates. These instructions pertain to the Sketcher service bundle.**

> :warning: **IMPORTANT! Recommended Template size: at least 50x50 px**

> :warning: **(draw.io)** IMPORTANT! if your viewer is **draw.io** please keep in mind these requirements: https://github.com/freeplane/freeplane/discussions/1496#discussioncomment-9479024

![demo_templates_sketcher](https://github.com/i-plasm/freeplane-scripts/assets/144830522/c3e365ce-7bb9-4bf7-b9fc-ac10469f2788)

Sketcher supports user-defined templates that help customize how sketcher creates images from scratch. The original image files will **NOT** be modified, but simply copied. 

Users can add as many templates as desired, for instance:
- for white background
- for grey background
- for grid paper
- for a draw.io-editable image, e.g:
  - A draw.io UML or Engineering or Network diagram
  - A draw.io Business diagram or a Infographic or a Venn diagram
  - A draw.io Flowchart
  - ... or your own custom diagram or design

For specifying template files, follow these steps:

1) Launch IntelliFlow and go to the configuration service (` Sketcher -> Configuration `). This will open the configuration text file ` sketcher-service-config.txt `.
 
2) Locate the image file to be used as template. Copy its full path.
   > :warning: **IMPORTANT! Recommended Template size: it should not be a tiny image, at least 50x50 px, otherwise it might be not possible to refresh the image viewer in Freeplane**
   >
   > :warning: **(draw.io)** IMPORTANT! if your viewer is **draw.io** please keep in mind these requirements: https://github.com/freeplane/freeplane/discussions/1496#discussioncomment-9479024

3) To add a template, insert the following line in your configuration file:
   - `template=<full_path_to_image_file>`
   - Note: you can add as many templates as needed, one line for each

4) Sketcher allows specifying a "main template", i.e the one that will be the default template. Simply insert the following line in your configuration file:
   - `main_template=<full_path_to_image_file>`

5)  Save changes to the file.

Example of a templates configuration:

~~~ ini
main_template=C:\Users\<user>\Pictures\gray_background.png
template=C:\Users\<user>\Pictures\grid_paper.png
template=C:\Users\<user>\Pictures\drawio_blank.png
template=C:\Users\<user>\Pictures\black_background.png
template=C:\Users\<user>\Pictures\200x300_white.png
~~~
