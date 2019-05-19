**Description:**

This Magento 2 plugin will fix SEO duplicate content issue by adding a new meta tag in <head> section of those CMS pages which are published on multiple store views. The newly added meta tag would be of following structure.

<link rel="alternate" hreflang="[store-language-variable]" href="[base-url][page-identifier]" />

**Installation:**

Drop the App directory to your magento 2 root directory

**Usage:**

Add the following XML to Content -> Pages -> Add New Page ( /Edit Already created Page) -> Design ->  Layout Update XML.


<body>
<referenceBlock name="head.additional">
 	<block class="FluidDigital\SeoFixer\Block\Fixer" name="seo.fixer" template="FluidDigital_SeoFixer::fixer.phtml"  before="before.head.end" />
</referenceBlock>
</body>
 

Feel Free to ask if you there are any questions!