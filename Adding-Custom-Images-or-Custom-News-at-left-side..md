# Introduction

Hello everyone.. On the main screen where patron image is displayed it goes blank in idle state. Now we can add there a default image or some related news of library. Many users are requested for this feature and finally its available.

# Requirment

* The default image size should be 300x400 pixels for better view.
* The news should be max 570 characters excluding title and footer note.
* Some basic knowledge of php code.

## Note: 
* At a time you can use either default image or news section.
* There is no User Interface available right now in admin panel for this setup. So you need to do it by hard coding. We are still working on it.

# Configuration

You can display a default image or news in that blank space.

## Display default image

* Open index.php file in editor.
* Goto line 61
* You'll find following code.

`echo " ";`

* Delete this line and paste the following code.

`?>`

`<div class="card animated fadeInLeft">` 

`<div class="img_container">`

`<img class="card-img-top img-responsive" src="img/300x400.png" alt="placeholder" />`

`</div>`

`<div class="card-block">`

`<div class="card-title text-info h4">`

`<!-- ** Title Here ** -->`

`</div>`

`<div class="h4" style="text-align: justify !important;">`

`<!-- Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of -->`

`</div>`

`<div class="h4 text-success">`

`<!-- ** Note here ** -->`

`</div>`

`</div>`

`</div>`

`<?php`

* Add image which you want to be displayed as default in the img directory and make change in the code at line number 64 `<img class="card-img-top img-responsive" src="img/300x400.png" alt="placeholder" />` change "300x400.png" to your added image name. This image should be having 300px width and 400px height resolution for good view.
* Example if my image name is "display.jpg" then the code will be

`<img class="card-img-top img-responsive" src="img/display.jpg" alt="placeholder" />`

* Save the file and check the result.

##  Display news or any information

* Open index.php file in editor.
* Goto line 61
* You'll find following code.

`echo " ";`

* Delete this line and paste the following code.

`?>`

`<div class="card animated fadeInLeft">` 

`<div class="img_container">`

`<!-- <img class="card-img-top img-responsive" src="img/300x400.png" alt="placeholder" /> -->`

`</div>`

`<div class="card-block">`

`<div class="card-title text-info h4">`

`** Title Here **`

`</div>`

`<div class="h4" style="text-align: justify !important;">`

`Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of`

`</div>`

`<div class="h4 text-success">`

`** Note here **`

`</div>`

`</div>`

`</div>`

`<?php`

* After that in the line number 68 add you title.
* Line number 71 you can add here news, updates or any kind of information which is at the most 570 characters long.
* Line number 74 you can add a footer note.

# Switching between default image and news display

As we mentioned above you can use either default image or news section at a time. To switch in between them follow the instructions.

## Switching default image to news section

* Comment line number 64 by adding `<!--` at start of line and `-->` end of that line.
* Uncomment line number 68, 71, 74 by removing `<!--` at start of each line and `-->` end of each line.

## Switching news section to default image

* Comment line number 68, 71, 74 by adding `<!--` at start of each line and `-->` end of each line.
* Uncomment line number 64 by removing `<!--` at start of line and `-->` end of that line.

### Note
For additional changes while switching in between follow the above guide for setup the image and adding information in section.


### Suggestion are welcome always.
### Feel free to contact.

Thank you
