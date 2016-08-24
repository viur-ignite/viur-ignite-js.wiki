Scroll smoothly to an element 


## Index
- [$.fn.scrollTo](#fnscrollto) - basic scroll function


## $.fn.scrollTo

The basic function. Select the Target by an jQuery-Object 

```js
$( '.mytarget' ).scrollto({
	speed: 1000,
	easing: 'swing',
	onScrollStart: function () {
		alert( 'started scrolling' );
	},
	onScrollEnd: function () {
		alert( 'finished scrolling' );
	}
});
```

### Options
**speed** (int)  
Optional. Duration of scrolling

**easing** (string)  
Optional. Scroll effect

**onScrollStart** (function)  
Optional. Callback function, called when scrolling starts

**onScrollEnd** (function)  
Optional. Callback function, called when scrolling finished
