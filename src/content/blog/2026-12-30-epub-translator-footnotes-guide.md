---
title: 'How to proofread translator’s notes in an EPUB'
description: 'Follow a footnote from the translated sentence to the note and back. A Polish example shows how to catch a working link that takes readers to the wrong place.'
pubDate: '2026-12-30T14:56:00-05:00'
updatedDate: '2026-12-30T14:56:00-05:00'
author: 'Rex Publishing'
heroImage: '/images/blog/2026-12-30-epub-translator-footnotes-guide.webp'
containHero: true
heroAlt: 'A mint arrow leads from a footnote back to its asterisk in an open book.'
draft: false
contentType: article
source: repo
---

<p class="text-sm text-gray-600">Ebook production · Editorial illustration by Rex Publishing with ImageGen · <a href="/images/blog/2026-12-30-epub-translator-footnotes-guide.webp">View original</a> · Updated December 30, 2026</p>

<p>Open the final ebook and tap the first note after a passage the translator rearranged. Read the note, close it or follow its return link, then read the next sentence aloud. If you have to hunt for that sentence, you have found a problem worth reporting before release.</p>

<h2 class="mt-10 mb-4 text-2xl font-bold">When two perfectly good links trade places</h2>

<p>Imagine a Polish family memoir. In the manuscript, the narrator mentions <em lang="pl">opłatek</em> first and <em lang="pl">Wigilia</em> second. The translator has supplied a note on the Christmas wafer and another on the Christmas Eve supper. In the English proof the sentence now reads:</p>

<blockquote class="my-6 border-l-4 border-teal-700 pl-5 italic">At Wigilia¹, my grandmother always saved a piece of opłatek² for the latecomer.</blockquote>

<p>If the production team renumbered the markers but left the explanations in their original order, both numbers can still open a note. The first tap will explain a wafer just when the reader needs to know what sort of gathering the grandmother is hosting.</p>

<p>Give the person preparing the EPUB a short record of the intended matches. In this invented example, the identifying words will survive another round of renumbering.</p>

<ul class="mb-6 list-disc pl-6 space-y-2">
<li><strong>“At Wigilia”</strong> should open the translator’s explanation of the Christmas Eve supper. On return, continue with “my grandmother”.</li>
<li><strong>“a piece of opłatek”</strong> should open the explanation of the wafer. On return, continue with “for the latecomer”.</li>
</ul>

<p>Keep a copy of that record alongside the approved translation. Where the author and translator both supply notes, include who wrote each one and check that the published wording makes the distinction clear. A reader could otherwise take a translator’s interpretation for a claim by the memoirist.</p>

<h2 class="mt-10 mb-4 text-2xl font-bold">Check the return trip in two reading apps</h2>

<p>Open the same exported file in the app your readers are most likely to use and in a second app. Start with the changed passages, then check the first note after each numbering restart and every note cited from more than one place. For a shared note, follow the second reference first. A single return link to the first occurrence can send you back several chapters.</p>

<p>In a pop-up, check that you can reach the last line at a larger text size. Dismiss it and see whether you can pick up the sentence. If the app takes you to a list at the end of the chapter, try the return link there. Record which route you took. A report that says only “note 2 works” leaves the next proofreader guessing.</p>

<p>For a screen reader check, start a sentence before the marker. Listen for what identifies the link, activate it, read the note and return. Check where speech resumes even if the page looks right. If the Polish terms sound odd, check the <a href="/blog/2026-06-11-multilingual-epub-language-and-tts-workflow-guide/">language markup in the translated EPUB</a> separately.</p>

<h2 class="mt-10 mb-4 text-2xl font-bold">What to send back to production</h2>

<p>A useful correction includes the filename, reading app and version, chapter, quoted words, expected note and actual result. For example:</p>

<blockquote class="my-6 border-l-4 border-teal-700 pl-5">Memoir proof 3, chapter 4, “At Wigilia”. Marker 1 opens the wafer explanation. It should explain the supper. Marker 2 opens the supper note. Please check both destinations and both return links after export.</blockquote>

<p>For the person editing the file, the <a href="https://www.w3.org/TR/epub-ssv/">W3C vocabulary</a> distinguishes the reference (<code>noteref</code>) from the footnote (<code>footnote</code>). Compare each link’s destination with the identifier on the intended note. The <a href="https://kb.daisy.org/publishing/docs/html/notes.html">DAISY examples</a> show how to mark up individual notes and grouped endnotes, including links back from notes collected at the end.</p>

<p>The <a href="https://help.apple.com/itc/booksassetguide/en.lproj/static.html">Apple Books Asset Guide</a> describes how its pop-up example uses an <code>aside</code> to keep the note out of the ordinary reading flow. Treat that as guidance for Apple Books. Our two-app check is an editorial recommendation. A reader who reaches a separate notes section can have a perfectly good experience if the route back is clear.</p>

<p>When the corrected file arrives, open the replacement and try the same words again. Keep the correction open until you can finish the grandmother’s sentence from both markers.</p>

<p class="mt-6">Planning a translated edition? Read <a href="/about/">about Rex Publishing</a> or <a href="/contact/">contact the team</a> with the language pair and formats you have in mind.</p>

<script type="application/ld+json">{"@context": "https://schema.org", "@graph": [{"@type": "Article", "headline": "How to proofread translator’s notes in an EPUB", "articleSection": "Ebook production", "author": {"@type": "Organization", "name": "Rex Publishing", "url": "https://rexpublishingcorp.com/"}, "datePublished": "2026-12-30T14:56:00-05:00", "dateModified": "2026-12-30T14:56:00-05:00", "image": "https://rexpublishingcorp.com/images/blog/2026-12-30-epub-translator-footnotes-guide.webp", "mainEntityOfPage": "https://rexpublishingcorp.com/blog/2026-12-30-epub-translator-footnotes-guide/"}, {"@type": "BreadcrumbList", "itemListElement": [{"@type": "ListItem", "position": 1, "name": "Home", "item": "https://rexpublishingcorp.com/"}, {"@type": "ListItem", "position": 2, "name": "Blog", "item": "https://rexpublishingcorp.com/blog/"}, {"@type": "ListItem", "position": 3, "name": "How to proofread translator’s notes in an EPUB", "item": "https://rexpublishingcorp.com/blog/2026-12-30-epub-translator-footnotes-guide/"}]}]}</script>
