# Which Version Should I Download.

## Local vs CDN?

The difference is in the JQuery. The Local version has `JQuery-3.2.1` inside the modules folder, so the size is much bigger, but it is can be used without internet connection on a local server. The CDN version ,on the other hand, uses (duh) a CDN to deliver JQuery. This version has many advantages. It is faster and may be less buggy. The CDN version cannot be used without access to the internet.

## Which should I Choose?

The CDN version is much better if you are actually using the program, but the local one is better for experimenting. The two versions have very little difference except where the access JQuery.

### Local Access

~~~~html
<script src="./modules/jquery-3.2.1.js"></script>
~~~~

### CDN Access

~~~~html
<script src="https://code.jquery.com/jquery-3.2.1.js" integrity="sha256DZAnKJ/6XZ9si04Hgrsxu/8s717jcIzLy3oi35EouyE=" crossorigin="anonymous"></script>
~~~~

[[What is a CDN?]](https://en.wikipedia.org/wiki/Content_delivery_network)