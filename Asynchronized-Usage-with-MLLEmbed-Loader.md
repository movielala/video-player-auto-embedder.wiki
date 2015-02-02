[Link to Example](https://github.com/movielala/video-player-auto-embedder/blob/master/examples/async-with-loader.html)

```html
<script>
    !function(e, t, n, s) {
        "use strict";
        var c, a = t.createElement(n), m = t.getElementsByTagName(n), r = m[0];
        a.async = !0, a.src = s, r.parentNode.insertBefore(a, r), c = function() {
            c.stack.push(arguments);
        }, c.stack = [], e.mllembed = c;
    }(window, document, "script", "../mllembed.js");

    /*
        This example is different than sync and async-with-requirejs because it uses mllembed-loader and it's lazycaller.

        All calls made here (like "mllembed('config', ...);" and "mllembed('ready', ...);") are not actually run
            and are pushed to lazycaller's stack. When mllembed is loaded, it looks for the "lazycaller.stack" array
            and executes every call stored in it.

        By doing this, we can fake these calls and make them look sync.
    */

    //Configuration
    mllembed('config', 'clientId', 'SomeCompany');
    mllembed('config', 'something', 'else');

    //Calling the API
    mllembed('ready', function (mllembed) {

        //Add a new iframe
        $('<iframe width="640" height="360" src="https://www.youtube.com/embed/zf_cb_Nw5zY?rel=0&amp;controls=0&amp;showinfo=0" frameborder="0" allowfullscreen></iframe>')
            .appendTo('body');

        //Run the automatic converter manually so it finds the iframe above
        mllembed.run();

        //Add another iframe
        var iframe = $('<iframe width="640" height="360" src="https://www.youtube-nocookie.com/embed/_cLvpJY2deo?showinfo=0" frameborder="0" allowfullscreen></iframe>')
            .appendTo('body');

        //Ask mllembed to convert the inserted iframe
        mllembed.convert(iframe[0]);

    });
</script>
```