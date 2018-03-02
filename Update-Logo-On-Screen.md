## Update Your College Institution Logo on Display Screen

There are two logos by default on the left & the right side of the display interface.
If you want to update your own logo follow the steps.

Note : Logo should be in square size.

Rename the logo file as "logo.jpg" (Left Side Logo) . 

Rename the 2nd logo file as "iso.png" (Right Side Logo)

Copy both the files in to "inout/img/" location. (Replace the existing files)

Open the index.php file in any editor.  

Uncomment the code the line number "from 23 to 25" and "from 31 to 33" which is looks like as follows.   

`23 <!-- <div class="col-xs-2 col-md-2 col-lg-2">`

`24 <img src="img/logo.jpg" height="125" width="125">`

`25 </div> -->`

`31 <!-- <div class="col-xs-2 col-md-2 col-lg-2" >`

`32 <img src="img/iso.png" style="float:right;" height="125" width="125">`

`33 </div> -->`

Now replace the below line on the line number 26.

`<div class="col-xs-8 col-md-8 col-lg-8 text-center main_title" >`

All set. Refresh your interface.




