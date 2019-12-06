Currently we are in the design phase of this project.

We do not go ahead and "break things".
We seek to follow a nuanced, crafted approach.

For now, this is a quick, rough summary of what we are busy with:

1. https://core.trac.wordpress.org/ticket/48486 provisionally referred to a "Compliance" tab.
Upon consultation in #core-privacy, we have agreed to use "Disclosure" instead.
This tab will exist both on the plugin page in the WordPress.org repository, as well as the "Disclosure" settings page in /wp-admin/.
Additionally, this plugin also proposes a "Permissions" settings page in /wp-admin/.
2. Upon consultation in #core-privacy, we have agreed that disclosures are voluntary.
The Plugins Team may choose none, any or all of these disclosures to be compulsory for inclusion in the WordPress.org repository.
2.1.1. As per @ipstenu (Slack handle)'s comments included in 3.2. below, the Plugin Team's stance will be that all such disclosures are voluntary.
3. Upon consultation in #core-privacy, we have concluded that disclosures should either be made in the readme.txt file or in a JSON file.
3.1. UPDATE 6 December 2019:  In order to facilitate smooth consultations, an example readme.txt file addressing elements of privacy was created here: https://github.com/carike-codes/disclosures-and-permissions-tabs/blob/master/README.txt  Comments received are being recorded here: https://github.com/carike-codes/disclosures-and-permissions-tabs/issues/1
4. Specific items that should be disclosed separately:
4.1. Any continued relationship not covered by the GPL (Anything that could potentially be regarded as SaaS.
4.2. Any plugin functionality that sends information to a third party (along the lines of AddToAny, etc.)
4.3. Upon consultation in #core-privacy, we decided to include compatibility with the Consent API as a separate disclosure item.
4.3.1. As per @ipstenu (Slack handle)'s comments included in 3.1. above, this is best addressed in a header, similar to "PHP Compatibility".
5. A form to submit potential security vulnerabilities should be added to the plugin pages on the WordPress.org repository.
Consider including a link to this planned functionality in the /wp-admin/ panel.