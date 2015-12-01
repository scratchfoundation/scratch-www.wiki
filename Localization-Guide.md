Making Scratch accessible to communities beyond those who speak English, and beyond the U.S.A., is very important to us. We make a lot of effort to make sure as many parts of our site are localized to as many different languages, in as many different regions, as we can. Part of our localization efforts involved making sure we properly tag all text on our website so that it can be translated by our localization community*.

In order to make Scratch translatable, we use a React plugin called [react-intl](http://formatjs.io/react/). React-intl provides components in which you can wrap text on the website which it uses to look up translations for various phrases on the site (we currently use the [beta for v2](https://github.com/yahoo/react-intl/releases/tag/v2.0.0-beta-1)). For static text inside of components, we use the `FormatMessage` component. For instance, say we have the following text on Scratch:
```
var React = require('react');

var HitchhikersGalaxyGuide = React.createClass({
    .
    .
    .
    render: function () {
        return (
            <p className=”box-content”>
                In the beginning the Universe was created. This has made a lot of people very angry and been widely regarded as a bad move.
            </p>
        );
    }
});
```

If we wanted to make this translatable, we would turn it into the following:
```
var React = require('react');
var FormattedMessage = require('react-intl').FormattedMessage;

var HitchhikersGalaxyGuide = React.createClass({
    .
    .
    .
    render: function () {
        return (
            <p className=”box-content”>
                <FormattedMessage
	            id: ’info.DouglasAdamsQuote’ />
            </p>
        );
    }
});
```

And we'd then add the string that is to be displayed into our template localization file, called `en.json`:
```
{
    .
    .
    .
    "info.DouglasAdamsQuote": "In the beginning the Universe was created. This has made a lot of people very angry and been widely regarded as a bad move.",
    .
    .
    .
}
```
Adding it to the template file ensures that when messages are loaded into the react component, this one will be found by the id check for `info.DouglasAdamsQuote`.

We occasionally use some of the other react-intl components – `formatMessage`, `FormattedHTMLMessage`, or `FormattedRelative` –but the are not likely to be used (more information on them is available [at react-intl](https://github.com/yahoo/react-intl/releases/tag/v2.0.0-beta-1)).

When assigning a string an ID, it’s important to give it a descriptive one. Generally, the pattern for id generation should follow the following guidelines:
* `id: ‘<name of component or view>.<brief description of what the string says>’`

The brief description should not be longer than 4 words total, and if it is more than one word, it should be in camel case. The exception to this convention is when a string is used in multiple components and/or views – for example, translating the word “About”. In these cases, the guidelines are as follows:

* `id: ‘general.<brief description of what the string says>’`

So, for the word “About” it might look like:
`id: ‘general.about’`

*If you are interested in becoming a translator for Scratch, please visit our localization portal at http://translate.scratch.mit.edu/.