# Attributes on demand


If an element emits an attribute, and nothing is there to listen for it, did the attribute actually get emitted?  More importantly, was it worth the extra processing power needed generate it, if no one cares?

Attribute reflection can certainly be useful, even in our new world where elements can emit custom state.

Some things that attribute reflection "can do" that custom state can't:

1.  The ability to conduct [wildcard matches](https://www.geeksforgeeks.org/wildcard-selectors-and-in-css-for-classes/).  Lack of this ability makes it problematic to use custom state for non binary state especially.
2.  Make the HTML state persistable via a simple myElement.outerHTML.
3.  Ability to style from externally may also be [impeded](https://www.abeautifulsite.net/posts/styling-custom-elements-without-reflecting-attributes/).
4.  Changes to state via attribute reflection can be done with mutation observers.  But this doesn't work for custom state.

The O-based web components take the following approach to reflection:

1.  Custom state reflection can be configured globally as part of the config object.
2.  Attribute reflection must be requested via CSS Properties:

```html
<style>
    up-down-counter {
        --attrs-to-reflect: count step-size;
    }
</style>
...
<up-down-counter></up-down-counter>
```

This can reflect any property, even properties that have no corresponding attribute in the set of observed attributes.

We use camelToKebab conversion.  So attribute step-size would correspond to property stepSize.




