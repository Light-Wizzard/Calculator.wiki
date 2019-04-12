Welcome to the Calculator wiki!

This Calculator is not like most other Calculators, I say that about every Calculator I have ever written, 
and I have written a few in my lifetime, so I sat down one day and looked at everything on the Internet, 
and I thought a Content Management System or CMS was what I needed, so I looked at all of them at that time, 
and found faults with all of them, 
and there is no way I can sell you on the way that one way is better than the other, 
use this Language instead of that Language, 
even Stupid people who think we do not need C++ since they invented Go, 
considering that Go is written in C++, one can not exist without the other, 
in fact most Operating Systems are written in C++, but times change, 
and so do Languages, for example HTML, XHTML, JavaScript, CSS, 
can be used to create an ePub, or eBook, a PDF, and of course a Website, 
so it is a very versatile language, but to be honest, 
I like Smart Phone Apps better than I do Web Apps, 
because I think my Website Sucks (Super Ugly Can Knot See) on my Smart Phone, 
and tables flip it out,
and it does not mater if that is Android or IoS, getting the controls to adjust to the correct size, 
will drive you mad, so my approach of using Qt Qml, may seem odd, since I still want to maintain my Website, 
but also want a Web App, but I do not want to maintain two programs, 
and I do not even know Qt Qml all that well,
but I do know HTML, and JavaScript, 
and that is all I need to make a Website,
but I also want a Web App, not just a Website,
a Web App does work, and needs to store information,
and be able to retrieve that information,
and I do not want to use Qt HTML5 over Qt Qml for one reason,
Felgo,
for those that may have never heard of it,
it uses a community edition of Qt Qml,
and adds Felgo Libraries to it,
Felgo used to called V-Play,
if you have heard of that,
like Qt it has a Free and Commercial License,
and in this wiki, I will define how to write and use this code,
and have it create your Website at the same time,
so your Web App and Website look the same,
at least they are written using the same code.

This may sound like a Pipe Dream at first,
meaning that if you plumb the pipes in a specific order,
they will defy the Laws of Physics,
making it easier to program Web Apps by using Qml,
because that is not my plan at all, 
I want to do this all in JavaScript,
this may sound like Magic at first, 
so let me show you a short example.

Qml JavaScript Engine is not the same as a Web based JavaScript Engine,
and the reason is simple, in Qml, this JavaScript gets complied into C++ code,
and it runs at the same speed,
it is compiled for the device it is used on,
so it runs as fast as that device can run it,
but if I run this same Web App,
its performance will dive for every user that is using it at the same time,
because the load is on server to serve the page,
and if you have server side script running,
that will slow down the performance even more,
so the decision of which one will perform better should not be a question,
the Web based App will always run slower for every user that uses it,
sure Cloud technology can help share the load,
and add more cost to the system you must maintain to run this service,
and if you did not know, WebView needs a URL,
and does not work with local resources,
so if you want to uses HTML Documentation, 
you have to maintain an HTML server.

If you already have a Website, and do not need this App to write one for you,
then you are missing the point of this,
I never stated you have to use this information to make your Website,
I only stated it can make a Web App using the same Code,
it is how you use a Web App that defines what they are,
in this case they work very simple,
too simple to understand how complex they can become,
but simple enough to understand how to use them,
so let me jump into the code, 
and this will example how I can created an Application that will run on any Device,
or Computer, regardless of OS the Client is running on,
so this means that if you are on Windows or MAC, or Linux,
it does not matter, the App will work on all of them,
and look as Native on all of them as Felgo can make them,
understand that Felgo has a dual License we will get too,
just like Qt, so nothing has changed,
but the way we write this type of App is about to change.

Qml uses tags to create objects, these objects can be assigned properties,
but when it comes down to using objects in Qml,
it is best just to figure out what Model you want to use,
so first I need to introduce a concept of a Template in Qml,
even for those that know what I mean,
I am about to define a Framework inside of Qml,
it is based on a JavaScript called Database.js,
in Qml this works great,
in a Web based JavaScript Engine it does not run the same way,
for example, inside the Database.js,
is the core of the functionality for a LocalStorage Database Application,
and that is what we want for our Web App,
but we must write a different library for it all together,
or have this one write that one,
which did you think I would prefer,
I like the concept that this Qml JavaScript App, 
will create the Web App, 
the JavaScript, CSS, and HTML files for a Web App,
and a special version for PDF files,
as well as XHTML files for ePub or eBooks, 
and then cover how to publish them via Lulu or Amazon,
the first thing you need to do is include QtQuick 2.x, 
next we include Database.js as Db,
as means we are casting it as an Object of this type,
as such it inherits functions contained in it,
so I will start slow and build up,
note that I am not actually running this code,
and only writing it from memory as an example,
so if it fails, please report it as an error and I will try to fix it,
my intent is not to actually run this code,
it would only be a miracle if this code runs, 
but understand how it has to be structured,
when my goals are to write one program that can run on any device that Qt and or Felgo supports,
because that list is in no way a limit, 
but the way it is structured is the key to how all the Magic is done with JavaScript,
let me break this down into easy chunks, 
first the Qml:
 
Basic Template for Calculator:

```
import Felgo 3.0
import QtQuick 2.9
import "Database.js" as Db
// CopyLeft by Jeffrey Scott Flesher
// Last Update: 11 April 2019
// Version 1.0.1
Page {
    id: pageCalculator
    // This text field uses qsTr so it is internalization, more on that later.
    AppText {
        id: appTextDecimals
        text: qsTr("Ask a Math Question using the bracketed math operator precedence method")
    }
    // A Text Box you can type or paste into
    AppTextField {
        id: appTextFieldAnswer
    }
    // A hidden Help text Field
    AppText {
        id: appTextHelp
        visible: false
        text: qsTr("Enter Equations so it runs from Left to Right, do not assume it knows normal Math precedence: ( 1 + 2 ) / ( 2 + 1 ) = 1 and not 1 + 2 / 2 + 1 = 2.5")
    }
    // The Equals button will make a call to Db to get the answer
    AppButton {
        id: appButtonEquals
        text: "="
        clip: true
        onClicked: Db.answer(appTextFieldAnswer.text);
    }
    // This button will toggle hide and unhide for the Help box
    AppButton {
        id: appButtonHelp
        text: "?"
        clip: true
        onClicked: appTextHelp.visible = appTextHelp.visible = false ? true;
    }
   
    ListModel {
        id: listModelCalculator
        Component.onCompleted: {
            console.debug("Db.dbInit()");
            Db.dbInit();
            console.debug("Db.setModel(rowid, ASC)");
            Db.setModel("rowid", "ASC");
        }
    } // end ListModel
} // end Page    
```

The Felgo library is required to run this example,
as it is this app will run under their Free License,
as long as we do not try to sell it,
intent will not get you into court unless they have reason to believe you have sold it without paying royalties,
so pay attention to this tutorial from front to end,
at the end will be the actual code, and it will run,
and do what it needs to do,
with all its bugs, 
but in the end, this app will run on all Platforms,
but in order to do that,
I must pick the right tool for the right job,
and right now I think it is Felgo,
but I have not yet published,
and that is what this project is all about,
I will document not only how to structure your Program using a Template,
but how to document it, 
for example, I wrote CopyLeft by,
when you use a Temple, you can handle them one of two ways:

1. Developers Application Style
2. Author Style

Developers like to show a history of all code they run,
so they will do this to the above example:

```
// CopyLeft by Me Myself I
// Last Update: 1 April 2020
// Version 1.0.2
//
// CopyLeft by Jeffrey Scott Flesher
// Last Update: 11 April 2019
// Version 1.0.1

```

If this code ever gets tags as being a Virus or Malware, or just a bug,
it has this Signature attached to it,
making it easier to track down and fix,
but Authors like to take risks,
and do not want to share credit,
this is not a bad thing,
it is called Anonymous,
and is more secure then the first method,
now let me explain why, internally I can track all this information using comments in my code,
if this code changes a lot,
I will not want to tie it to a person who originally made the Template,
because an Author will always completely rewrite a Template to fit their needs,
so it will never actually reflect their original concept,
meaning they understand all the code,
and are willing to take the risk they think it has based on what they know about it,
this may seem vague, 
but if you comment your code very well,
no matter what Language you write it in, 
just start off with what dialect it is so it can be translated,
for example en_US, en_GB or en_AU, just an example of English,
trust me Mate does not mean the same in en_US as it does in en_AU,
such that being clear about what Language you write comments in,
is as important as the comment themselves,
and all Authors should always track all their code Manually,
meaning they are not using Code Comments,
because those can be misleading,
for example, I was given code that some crazy person wrote, 
according to the person who brought it to me,
but after going through the code and searching the internet,
I found all the code snippets he used to write the code,
and also figured out he was not so crazy in the way he did so,
so even though that person is now dead, because they committed Suicide,
the code they wrote was not crazy, and no this was not a Debian App,
so do not ask,
my point is clear, without those comments, 
I never could have figured out who wrote it,
I myself use examples cut and paste into a program I am writing,
what if that turned out to be a Virus or Malware,
who is Responsible,
and the answer is who ever runs it,
and that is normally the End User,
so what responsibility does an Author have?

The Author is who is going to use it,
so that is normally everyone that uses it,
and if I am the Author, I have the Right to make my own Comments,
and change the code anyway I feel fit,
so the comments will may not even apply by the time the Author gets done,
so why track them in the first place,
imagine if the Government wants to use this Template to write an App,
do you think they want my Name in it?
I think not, but how does a License or Copyright apply here?
It does not, and why is simple, the Math Library or Libraries,
have their own Licenses,
Qt has theirs, Felgo has theirs,
but this App is suppose to be a Template,
and if I apply a lot of Rules and Regulations for its Usage,
and what Comments must be keep, 
and what License agreements must be accepted in order to use this Project,
you may not want to use it at all,
this is not a Political Statement, 
but if the Government of any country or a Corporation wants to use Open Source Projects,
they must be able to separate themselves from the coders themselves,
so this Project is all about what I call CopyLeft by,
not to be confused with any Wacky Pedia concept about CopyLeft,
for this Project, it only means you are not only Free to remove all Comments, 
you can decide if you want to even track them,
in case one of the Programmers commit suicide, 
that was not just a rumor I just started,
people get freaky about this subject,
and when ever it happens in some organizations,
you have to review all the code,
and that is what is done internally when a anyone decides to use a Template,
so I bring this up now, so I can example all the examples from top down,
so I do not lose you with concepts,
we first had to chose what Library we used, 
I still have to define the Database.js,
and this is the heart of LocalStorage,
and I still have to example how this will write a Web App for you automatically,
that is still Magic at this point, 
what method you use to document your code is up to you,
I do not add any restrictions to any code I write,
this is not a Framework, it is just a Template,
do not confuse the two concept,
the difference is easy, Qt and Felgo are both Frameworks,
as is LocalStorage,
a Template like above, only uses those features in those Frameworks,
and uses JavaScript to do all the heavy work,
and I personally have no idea how others will use this Code,
so I want to write it with Flexibility in mind,
so my Comments are only written for this Tutorial,
and in your Actually code would make no sense,
so if you use any of my code, keep this in mind.

The Database is an abstract concept called LocalStorage,
it varies on all Devices,
in order to use it, I want to keep it simple,
so I wrote all the Functions I think most people will need,
the concept is simple, it has some global variables that only it can see,
this concept is unlike a Web Based JavaScript Engine,
so I use setters and getters for all my Global variables,
and I do not uses a Singleton for many reasons,
so do not treat Db as a Global Variable,
instead use LocalStorage to save state changes,
so it can keep track after shut down, and on start up,
you can save ques, and a list of last commands,
and present them as History,
but how they interact with Qml is well documented,
if I need to know the state of any Qml Object,
use an exported property alias for that tag,
this can be done in the GUI Design mode,
you will see an Eyeball that will toggle the state of Visibility,
next to it is a square box,
click on it and you will get an Alias:

```
    property alias appTextFieldAnswer: appTextFieldAnswer

```

This will allow us to access a setting that is on one page,
while you are on another,
and will be used a lot later on,
so it is a concept you need to understand,
you could just type this in, if you do not like the Design mode,
but I like to use the right tool for the right job,
but show the end result, so you know what code I am referring to,
do not click on the Eyeball, and do not ask me what that does,
that is like saying do not touch the Red Button,
we only care about making the alias,
so if we need to know about this answer on another page,
we have access to it,
in JavaScript we only need its ID,
for example:

`appTextFieldAnswer.text = "This"`

This tutorial will take me about a week to finish,
the time stamp will show you how much time has elapsed,
but when you reach this message,
it means this Tutorial is not finished,
and I will try to lead off with what is next,
I will eventually have to break these Lessons into Pages,
so by the end, you will have an Application that will run this Calculator example,
and by using JavaScript, I will write a function,
that will be used to create a Web App for this Page,
it will create these pages in either the Database or the File System,
using LocalStorage,
the purpose of this feature is not only for testing this against Web Engines,
it allows us to create a WebView of this Application,
and display it inside the App itself,
at first thought, you might think that is a worthless feature, 
but what it allows Developers to do,
is work on a Web App in Real-Time,
to get from LocalStorage to your actual Website,
requires ssh, this can be installed on most Android or IoS systems,
and is standard in most Unix or Linux based Systems,
and in Windows you install it like an App,
bash also would be a nice feature to add to Windows,
Felgo has a Windows Installer that takes care of most of its requirements,
this Template will include its own version of math.js, decimal.js, and bignumber.js,
and will include the bash script that will use grep and sed to create these files,
from the latest versions of these libraries,
so you can update your own manually as new versions come out,
or work on custom versions,
this bash script is required to make the JavaScript files I use in this Template.
Without a Tutorial, you would not understand the Code,
as easy, and I will try to finish it as soon as possible,
but I am trying to write this at the Beginner level of Qml and JavaScript,
but most assume you want to use this Application Template for a reason,
and knowing how to use it, is more important then just code examples,
I want you to understand why I make Comments,
and how you should react to them in the code,
there needs to be code of Honor, 
and this project will define this code,
but as far as any requirements for License or Copyright,
this project has none,
it does not try to alter any Comments in the Library,
nor remove any Licenses,
it too must abide and agree upon the use of their Licenses and Copyrights,
as well as Qt and Felgo,
so adding any more Licenses or Copyrights notices to any code in this Project,
would be redundant, since all of them apply to this code as well,
since they are the building blocks,
it all comes down how to use their Libraries in your code,
and once you download a Template that I have yet to post,
because I have yet to create it, 
considering that is what this tutorial is all about, 
which is writing this Template,
which when complete will be completed,
hence the code you can download,
I only recently got Math.js to work,
it was a BigNumber.js thread that came to a solution about the use of "strict"; in JavaScript,
this causes Qml JavaScript, not to be confused with QScript,
like JScript, those were just Projects,
the only JavaScript Engine you need to worry about is the one you are writing for,
in in this case it is version 5.11.1 of the Qt SDK, using the Felgo installer,
I also have an Installer I have a Repo for it:
https://github.com/Light-Wizzard/felgo-qt-bash-installer
I hope it works for you,
if not file a ticket, and I will try to fix it,
I am going to update the Android SDK and NDK to have Version control.

By the end of this Tutorial, you should understand how it all works,
it is more then just the code, it is how you code it,
and what tools you use to code it,
and how you translate that code into a Web App,
that will run itself.

I always have to read everything I write at least 3 times because I am dyslexic, 
even then I see words in mind that are not in the text,
so I miss many mistakes, and that is how I made the to begin with,
so I will try to fix those as I go along, so this will require a lot of Updates,
while I am writing it,
since I am working on but the Tutorial and the Code,
I have not even re-read this once.

