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
<meta name="created" content="2019-04-21T00:12:48.510Z">
</head>
<body>
<p id="test" class="testclass" lang="en">Testing 123...</p>
</body>
</html>
```

Not pretty, I call this Minimized level 1, each tag or element on its own line,
and no extra space for pretty,
so I have some work to do, I need to set level padding.
and I need to add a test for all tags and elements. 
I imagine it will take me just as long to write all the Tests,
as it did working on all the framework it took to make them,
so about a week, and I would like the output to be pretty,
without having to use a pretty function, and I will want to have the configuration options,
so I can create Minimized files like this, with options to remove newlines,
so you do not need to minimize your files, just specify the options.

It is clear that with the currently under 8,000 lines of JavaScript,
I wrote a fully functioning XHTML or HTML Framework called WebPageMaker,
that can be used in JavaScript to make Web Pages, not DOM Pages, 
I used Felgo FileUtils in my writeFile function, under Web Engines,
you will not be able to run this, and would have to use LocalStorage Database instead,
under Qt you will have to write your own function to write files to disk using C++.

The concept is clear, I can configure the Languages I support, 
the DocTypes I support, and the Browsers I support, 
and I still need to add a feature to create a mixed model, that uses JavaScript,
so I can create a file that supports all Browsers in one file, 
but that is not what I want to do, I want to point users to the correct folder,
so the code is written just for their browser, using the correct Language,
and DocType, which is a bigger deal when it comes to ePub or eBooks, and PDF formats.

This Library allows you to Programmatically create Web Pages,
how you use it is up to you, and why I made it standalone,
in this project the database will interact with all the code Programmatically, 
so I will store how I want the Web Pages created in a Database,
loop through it when you push the button, creating the Web Pages from the Database,
using keywords that translate to that function by name.

After I finish this project, I can move on to the Database,
and then to Webook, which will do all the Magic of creating Web Pages, 
for database entries, using a Web Book concept.