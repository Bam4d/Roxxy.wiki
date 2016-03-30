***

![roxxy](https://github.com/Bam4d/Roxxy/blob/master/wiki/images/Roxxy.png)


***


# Roxxy - Rendering Proxxy

Roxxy is a rendering proxy that uses Chromium Embedded Framework (CEF) as a headless browser.

Currently building and tested on ubuntu 14.04 x64

## Why?

Imagine you want to write a program that looks at websites and collect some information such as the images or a list of data points on teh page such as the prices... easy right? 

Not quite...

Modern websites are filled with complicated scripts and HTML5 features that dynamically load in data asynchonously or when the user scrolls down the page etc.. 
If you just write a python tool that makes a request to the url and returns the html, you will find that the html you are recieving is missing loads of information for many URLs

Roxxy can be used to execute html pages that require large amounts of javascript processing and then send the rendered and complete html back to the user.

Super simple script (python/ruby/etc..) -> Roxxy -> Complicated website

Roxxy takes away all of the complicated javascript and rendering processes and leaves you with a super simple html page.

## How?

Roxxy uses facebook's Proxygen server library to wrap Chromium Embedded Framework as a headless browser.

Concurrency is achieved by starting several browser instances (currently 20 because its hard coded) and putting them into a pool. Each browser is assigned one incoming request at a time, as soon as the HTML has been rendered, this browser is returned back to the pool.

In theory on large servers, the browser pool could consist of several hundred browsers.. meaning very high throughput