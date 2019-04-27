Welcome to the Calculator wiki!

This page is dedicated to the WebPageMaker, 
which is a concept in JavaScript that relates to creating actual Web Page Files,
it does not use the DOM, 
so the App has to have the ability to read and write files from LocalStorage,
so keep in mind that Web JavaScript Engines do not allow this,
so I am using a C++ call to a Felgo File Utility to write the files,
so let us take a look at the test function:

```
function test() {
    // Create a local string to store the WebPageMaker data in
    let webPage = "";
    // We will iterate thruogh the DocTypes so get its Length
    let docTypeLength = WebPageMaker.getSupportedDocTypesLength();
    // We will iterate thruogh the Languages so get its Length
    let lanuagesLength = WebPageMaker.getSupportedLanguagesLength();
    // We will iterate thruogh the Browsers so get its Length
    let browsersLength = WebPageMaker.getSupportedBrowsersLength();
    // iterators
    let langIndex = 0;
    let docTypeIndex = 0;
    let browserIndex = 0;
    console.debug("docTypeLength=" + docTypeLength)
    console.debug("lanuagesLength=" + lanuagesLength)
    for (langIndex = 0; langIndex < lanuagesLength; langIndex++) {
        console.debug("getSupportedLanguages(langIndex)=" + WebPageMaker.getSupportedLanguages(langIndex))
        for (docTypeIndex = 0; docTypeIndex < docTypeLength; docTypeIndex++) {
            for (browserIndex = 0; browserIndex < browsersLength; browserIndex++) {
                // If you want to test Lulu
                // WebPageMaker.setLulu(true);
                // Set the Language
                WebPageMaker.setLanguage(WebPageMaker.getSupportedLanguages(langIndex));
                console.debug("getSupportedDocTypes(docTypeIndex)=" + WebPageMaker.getSupportedDocTypes(docTypeIndex));
                // Set the DocType
                WebPageMaker.setDocType(WebPageMaker.getSupportedDocTypes(docTypeIndex));
                // Set the Browser Type
                WebPageMaker.setBrowser(WebPageMaker.getSupportedBrowsers(browserIndex));
                // Create the DocType
                webPage = WebPageMaker.docType(WebPageMaker.getSupportedDocTypes(docTypeIndex));
                // Create the HTML tag
                webPage = webPage + "\n" + WebPageMaker.htmlStart();
                // Create the HEAD tag
                webPage = webPage + "\n" + WebPageMaker.headStart("");
                // Create the META tag for character set
                webPage = webPage + "\n" + WebPageMaker.meta("", "", "", "charset", "", "");
                // Create the META tag for  for date created
                webPage = webPage + "\n" + WebPageMaker.meta("", "created", WebPageMaker.getTimeStamp(), "", "", "");
                // End HEAD tag
                webPage = webPage + "\n" + WebPageMaker.headEnd();
                // Create BODY tag
                webPage = webPage + "\n" + WebPageMaker.bodyStart("", "", "");
                //Do something
                webPage = webPage + "\n" + WebPageMaker.p("test", "testclass", "", "", "", "en", "", "Testing 123...");
                // End BODY tag
                webPage = webPage + "\n" + WebPageMaker.bodyEnd();
                // End HTML tag
                webPage = webPage + "\n" + WebPageMaker.htmlEnd();
                // Write it to a file with a structure like below under LocalStorage:
                // Linux and MAC=~/.local/share/Calulator/Test
                // Windows=C:/Users/<USER>/AppData/Roaming/Calulator/Test
                // Test->DocType->Browser->Language/test.html
                if (! writeFile("Test/" + WebPageMaker.getSupportedDocTypes(docTypeIndex) + "/" + WebPageMaker.getSupportedBrowsers(browserIndex) + "/" + WebPageMaker.getLanguage() + "/test.html", webPage)) {
                    console.debug("Error writeFile: ")
                }
            } // end for (browserIndex
        } // end for (docTypeIndex
    } // end for (langIndex
} // end test
```
When you run the code you will a page that says "WebPageMaker Test",
with a button the says "Make", as in Make the Pages,
which is does under LocalStorage, see comments in code for location for OS.

The page it made for HTML5 for Chrome and en:

```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="created" content="2019-04-26T05:48:06.545Z">
</head>
<body>
    <a id="test_a" class="testclass" href="#test_video">Test link Video</a>
    <br>
    <abbr id="test_abbr" class="testclass" title="Element">Element is an HTML tag wiht no ending.</abbr>
    <br>
    <abbr id="test_acronum" class="testclass" title="Tag">Tag is an HTML Element with an ending.</abbr>
    <br>
    <address id="test_address" class="testclass">123 Anywhere way, Somewhere, 123456</address>
    <br>
    <object id="test_applet" name="test_applet" class="testclass" width="150" height="25"><param id="test_applet_parm" class="testclass" name="code" value="HelloWorld.class"></object>
    <br>
    <p id="test_p" class="testclass" lang="en">Click on the sun or on one of the planets to watch it closer:</p>
    <img id="test_img" class="testclass" style="" src="planets.gif" width="145" height="126" usemap="#planetmap" alt="Planets">
    <map id="planetmap" name="planetmap" class="testclass">
        <area id="test_area_sun" alt="Sun" coords="0,0,82,126" href="sun.html" shape="rect">
        <area id="test_area_mercury" alt="Mercury" coords="90,58,3" href="mercury.html" shape="circle">
        <area id="test_area_venus" alt="Venus" coords="124,58,8" href="venus.html" shape="circle">
    </map>
    <article id="test_article" class="testclass">
    <h1 id="test_h1" class="testclass">WebPageMaker News</h1>
        <p id="test_article_p" class="testclass">WebPageMaker is an (X)HTML file maker.</p>
    </article>
    <p id="test_aside_p" class="testclass">WebPageMaker can be used in a CMS</p>
    <aside id="test_aside" class="testclass">
        <h2 id="test_aside_h2" class="testclass">CMS</h2>
        <p id="test_article_p" class="testclass">A CMS is a Content Managament System</p>
    </aside>
    <audio controls="controls" id="test_audio"<source id="test_audio" src="audio.oga" id="undefined" type="audio/ogg id="undefined"><source id="test_audio" src="audio.mp3" id="undefined" type="audio/mpeg id="undefined">><source id="test_audio" src="audio.oga" id="undefined" type="audio/ogg id="undefined"><source id="test_audio" src="audio.mp3" id="undefined" type="audio/mpeg id="undefined"></audio>
</body>
</html>
```

This is pretty, Not pretty, I call this Minimized Level 1, each tag or element on its own line,
and no extra space for pretty,
I added a `prettyPrint` function to set level padding,
setting it to 0, will set the Minimized Level to 1,
and I still need to add a test for all tags and elements,
I am up to audio tag, and much to my surprise, it just worked the first time,
but I am still in the A's, so this is the A team,
and I just love it when it a plan comes together.
I imagine it will take me just as long to write all the Tests,
as it did working on all the framework it took to make them,
so about a week, and I would like the output to be pretty,
without having to use a pretty function, and I will want to have the configuration options,
so I can create Minimized files like this, with options to remove newlines,
so you do not need to minimize your files, just specify the options,
so it will have a minimizeIt function when complete.

It is clear that with the currently under 8,000 lines of JavaScript,
I wrote a fully functioning XHTML or HTML Framework called WebPageMaker,
that can be used in JavaScript to make Web Pages, not DOM Pages, 
but pages specific to the Browser, DocType and OS.

I used Felgo FileUtils in my writeFile function, under Web Engines,
you will not be able to run this, and would have to use LocalStorage Database instead,
under Qt I had to write my own function to write files to disk using C++,
this took a while, not as easy as I first thought, 
I just finished it, so this test page can now copy binary files.

https://felgo.com/developers/forums/t/issue-with-fileutils-copyfile-with-binary-content

The concept is clear, I can configure the Languages I support, 
the DocTypes I support, and the Browsers I support, 
and I still need to add a feature to create a mixed model, that uses JavaScript,
so I can create a file that supports all Browsers in one file, 
this is not as easy as it sounds, 
and why that is not what I want to do, I want to point users to the correct folder,
so the code is written just for their browser, using the correct Language,
and DocType, which is a bigger deal when it comes to ePub or eBooks, and PDF formats,
so I do not have an Hacks used as work arounds.

This Library allows you to Programmatically create Web Pages,
how you use it is up to you, and why I made it standalone,
in this project the database will interact with all the code Programmatically, 
so I will store how I want the Web Pages created in a Database,
loop through it when you push the button, creating the Web Pages from the Database,
using keywords that translate to that function by name.

After I finish this project, I can move on to the Database,
and then to Webook, which will do all the Magic of creating Web Pages, 
for database entries, using a Web Book concept.