## ga (Google Analytics)

> A modified version of the [angular-ga](https://github.com/panrafal/angular-ga) module, the `ga` directive helps easily bind Google Analytics events to HTML elements.

### Use ga directive in html (from the [angular-ga](https://github.com/panrafal/angular-ga) docs)

Contents of the directive should be the array of parameters for `ga()` function. 
You can skip the enclosing array '[]' if you start with the single-quote character.

Of course, you can use angular expressions, as this is evaluated.

Both samples are equivalent to calling `ga('send', 'event', 'player', 'play', video.id)` on the `click` event:

```html
<a href="#" ga="'send', 'event', 'player', 'play', video.id"></a>
<a href="#" ga="['send', 'event', 'player', 'play', video.id]"></a>
```

You can call `ga` several times by passing an array of arrays:

```html
<a href="#" ga="[['set', 'metric1', 10], ['send', 'event', 'player', 'play', video.id]]"></a>
```

You can change the event by providing `ga-on` attribute:

```html
<input type="text" ga="'send', 'event', 'focus'" ga-on="focus" />
```