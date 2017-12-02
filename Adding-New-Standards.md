The process for adding a standard for blocking to the extension is pretty simple.  All the standards are documented in the `sources/standards` directory in the [repo](https://github.com/snyderp/web-api-manager/tree/master/sources).  Each JSON file in this directory describes a standard.  I think the structure of the JSON file is mostly self-explanatory, except for the `subsection_number` and `subsection_name` keys, which are used for enabling blocking just a subsection of a larger standard (e.x. the canvas API, which is part of the larger HTML5 standard).

The WebGL standard is documented in two files (since its covered by two standards): WEBGL.json and WEBGL2.json.

The JSON files try to document every method defined in the standard.  You can find these methods by looking up the standard spec, and then finding all the methods defined in the standard's WebIDL definitions ([WebIDL](https://developer.mozilla.org/en-US/docs/Mozilla/WebIDL_bindings) is a test format for describing javascript interfaces, that resembles C++ header files).  So, in the example of WebGL, the standard is [here](https://www.khronos.org/registry/webgl/specs/latest/2.0/), and then WebIDL is [here](https://www.khronos.org/registry/webgl/specs/latest/2.0/webgl2). (unfortunately the WebIDL definitions are not always so nicely provided in their own text file, sometimes it has to be taken out of the HTML).

Then, once you have the WebIDL, its just a matter of finding all the methods defined, and tying them to their location in the DOM.  For example, the WebGL2 WebIDL defines a large number of methods on the WebGL2RenderingContext object.  Take the line:

```
	void bufferData(GLenum target, GLsizeiptr size, GLenum usage);
```

This defines a method called `bufferData` on the `WebGL2RenderingContextBase` interface.  Normally we'd expect to find something called `WebGL2RenderingContextBase.prototype.bufferData` in the DOM, but, the `[NoInterfaceObject]` rule (found above `interface WebGL2RenderingContextBase`) tells us that there is no such thing as `WebGL2RenderingContextBase` in the DOM.  However, down the page there is this definition:

```
interface WebGL2RenderingContext
{
};
WebGL2RenderingContext implements WebGL2RenderingContextBase;
```

which says that `WebGL2RenderingContext` will have all the methods defined in `WebGL2RenderingContextBase` on it.  And, if we confirm this by typing `WebGL2RenderingContext.prototype.bufferData`, this function exists.

There are a couple of other rules in WebIDL that can make things occasionally trickier, but they are rare, and the above will capture 95% of the methods that need to be documented.