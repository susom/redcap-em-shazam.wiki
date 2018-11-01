Rather than make html tables, you can also use bootstrap 4's flexgrid which is pretty snazzy.

Here is an example dictionary I recently made:

```html
<div class="shazam-box d-flex flex-wrap">
    <div class="d-flex">
        <div class="p-2">
            <div class='shazam label'>q1:label</div>
            <div class='shazam'>q1</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q2:label</div>
            <div class='shazam pl-2'>q2</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q3:label</div>
            <div class='shazam pl-2'>q3</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q4:label</div>
            <div class='shazam pl-2'>q4</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q5:label</div>
            <div class='shazam pl-2'>q5</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q6:label</div>
            <div class='shazam pl-2'>q6</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q7:label</div>
            <div class='shazam pl-2'>q7</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q8:label</div>
            <div class='shazam pl-2'>q8</div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q9:label</div>
            <div class='shazam pl-2'>q9</div>
            <div shazam-mirror-visibility="q9b" class='other pl-2'>
                <div class='shazam'>q9b:label</div>
                <div class='shazam'>q9b</div>
            </div>
        </div>
    </div>
    <div class="d-flex">
        <div shazam-mirror-visibility="q2" class="p-2">
            <div class='shazam label'>q10:label</div>
            <div class='shazam pl-2'>q10</div>
            <div shazam-mirror-visibility="q10b" class="other pl-2">
                <div class='shazam'>q10b:label</div>
                <div class='shazam'>q10b</div>
            </div>
        </div>
    </div>
</div>
```

Then, for CSS:
```css
/** Get rid of the green highlight background **/
#questiontable {
    background-color: #fff;
    border: none;
}

/** Remove borders **/
#questiontable tr td {
    border:none;
    
}

/** Can't remember this one... **/
td.context_msg {
    display:none;
}

/** Set the width of each 'box' in my flexgrid.  You could also do max-width or min-width for more variation **/
.shazam-box div {
    width: 300px;
    margin-right: 5px;
}

/** I have a few embedded divs for 'other' info where I needed them to be less than the width above to not overflow **/
.shazam-box div div.other {
    max-width: 250px;
}

/** Fancy labels **/
.shazam-box div.label {
    border: 1px solid #236aa7;
    border-radius: 5px;
    vertical-align: middle;
    font-size: 110%;
    padding-left: 5px;
    margin-bottom: 3px;
    color: #FFF;
    background-color: #337ab7;
}

/** Move reset button to the left side **/
.resetLinkParent {
    margin-top: 5px;
    text-align: inherit;
}

/** Turn off the required label **/
.requiredlabel { display:none;}
```

And, lastly, javascript:
```javascript
$(document).ready(function(){

    // Change the html layout of the action buttons on the bottom
    $('#__SUBMITBUTTONS__-tr td:first')
    .remove();
    
    $('#__SUBMITBUTTONS__-tr td:first')
    .removeClass('col-5')
    .addClass('text-center');

    // Cancel button - make it red and move it to the left
    $('button[name="submit-btn-cancel"]')
    .removeClass('btn-defaultrc')
    .addClass('btn-danger')
    .css({"float":"left","margin-top":"6px"});

    // save button - make it bigger and move it to the right side of the page
    $('#submit-btn-saverecord').addClass('btn-lg').css({"float":"right", "width":"50%"});

    // Cleanup the style of the resetLinkParent so I can adjust it with CSS and also make it so it isn't a tab-stop
    setTimeout(function() {
    	$('.resetLinkParent').removeAttr('style').find('a').attr('tabindex', '-1')
    }, 500);
});
```

Example Image:
[Example Output](https://drive.google.com/file/d/1e0QusIHxAX2sqXr3rUQEARsqVNitMLBr/view?usp=sharing)