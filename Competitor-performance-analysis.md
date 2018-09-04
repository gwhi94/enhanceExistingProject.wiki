# **Competitor** - http://todolistme.net/ 

Performance audit taken using Googles lighthouse audit service.

Performance metrics:

**todolistme**<br/>

**Contents to be visually populated:** 9.6 seconds <br/>
**Websites primary content is visible:** 3.3 seconds <br/>
**Website fully interactive at:** 11.8 seconds <br/>
**Performance index:** 34/100 <br/>
**Best practices score:** 69/100 <br/>
**Progressive App Score:** 18/100 <br/>

**Our App** <br/>

**Contents to be visually populated:** 2.9 seconds<br/>
**Websites primary content is visible:** 4.6 seconds<br/>
**Website fully interactive at:** 6.3 seconds<br/>
**Performance index:** 73/100<br/>
**Best practices score:** 75/100<br/>
**Progressive App Score:** 27/100<br/>

As you can see our web app beats the competitor in almost all categories listed above, other than loading the primary content, but is quicker to load overall.<br/>

In order to improve the competitors web app, the following could be done for **performance**:<br/>

**1.** Eliminate render blocking resources, critical scripts can be delivered inline and non critical scripts delivered using 'async' or 'defer' . For CSS stylesheets, split them into separate files and adding a media attribute to each stylesheet link. Then organise them using a media query depending on what device the user is using, this allows the browser to call only the stylesheet needed for that device.<br/>

**2.** Improve ad loading times. One particular ad took almost 0.5 seconds to load, with a file size of 49.2kb, there are 3 total ads on the page, consider reducing these for better performance.<br/>

**3.** Image streamlining, with a total of 37 loaded images and a collective loading time of around 5 seconds, consideration needs to be taken on whether they are all necessary, for example the background image (129kb) takes 1.2 seconds to load, perhaps no background would work better here, given the purpose of the app. <br/> 

**4.** Viewport meta tag should be included to cater for mobile devices efficiently and increase performance.<br/>

**5.** JavaScript should be minified, this will give an estimated loading boost of 0.28 seconds<br/>

**6.** Serving images in next gen formats such as JPEG 2000 offers better compression than older formats such as PNG and standard JPEG<br/>

**7.** Main thread work takes a total of 9.8 seconds, with script evaluation on its own taking almost 6 seconds, this could be sped up by delivering the JS in smaller payloads.<br/>

**8.** Put all CSS in one file and minify it, currently there are two CSS files unminified. <br/>



 
