# Welcome to the era-translations wiki!

## Table of Contents

  * [Overview of ERA languages](#overview-of-era-languages)
    * [Interview languages](#interview-languages)
    * [Translations](#translations)
  * [The structure \- or what needs to be translated](#the-structure---or-what-needs-to-be-translated)
    * [The matrix of components and their translation state:](#the-matrix-of-components-and-their-translation-state)
    * [Interface and ERA terms](#interface-and-era-terms)
    * [Biography](#biography)
    * [Quotes](#quotes)
    * [Subtitles](#subtitles)
    * [Transcription](#transcription)
    * [Images](#images)
    * [Countries](#countries)
    * [Project Partners](#project-partners)
    * [Resistance Movements](#resistance-movements)
    * [About ERA](#about-era)
    * [Participate](#participate)
    * [Press, Imprint, Contact](#press-imprint-contact)


## Overview of ERA languages

In the context of ERA translations we distinguish between ›interview languages‹ and ›translations‹.

### Interview languages

Original language of the video interviews.
The eye witness’ mother language.
The audio track of the interview.

Currently ERA has the following interview languages:

- French
- German
- Italian
- Polish
- Slovenian

### Translations

All interviews and **all** other texts are already translated into **English**.

**The longterm goal is to translate all content into all other languages as well.**

So far the list of translations consists of:

- English (100% done)
- French (only partially)
- German (only partially)
- Italian (only partially)
- Polish (only partially)
- Slovenian (only partially)

## The structure - or what needs to be translated

### The matrix of components and their translation state:

          | Interface & ERA terms | Biography | Quotes | Subtitles | Transcription | Images | Countries | Project Partners | Resistance Movements | About ERA | Participate | Press | Imprint | Contact
--------- | --------------------- | --------- | ------ | --------- | ------------- | ------ | --------- | ---------------- | -------------------- | --------- | ----------- | ----- | ------- | -------
English   | ✅ | ✅| ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅
French    | no | partially | partially | no | partially | partially | ✅ | no | no | no | no | no | no | no
German    | no | partially | partially | no | partially | partially | ✅ | no | no | no | no | no | no | no
Italian   | no | partially | partially | no | partially | partially | ✅ | no | no | no | no | no | no | no
Polish    | no | partially | partially | no | partially | partially | ✅ | no | no | no | no | no | no | no
Slovenian | no | partially | partially | no | partially | partially | ✅ | no | no | no | no | no | no | no

✅ means that the translation is complete - but still might be improvable


**Partially** means, that in addition to the English translation also the translation into the interview language is available. For example for the Italian resistance fighter Fernando Cavazzini the biography, quotes and image descriptions are already translated into Italian.

**no** simply means it is not available yet. This is where we need your help!


### Interface and ERA terms

The interface translations contain generic content like ›home‹, ›menu‹, ›cameramen‹ etc. and ERA specific terms like ›Mission statement‹, info messages, etc.

Here you can find an example of the [English translation of the ERA interface](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/era.yml)


### Biography

![Biography Screenshot](/CultureLabs-eG/era-translations/wiki/images/biography.png)

The short biography of the interviewed witnesses, for example the [English translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/shortbio.yml) or the [German translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/de/shortbio.yml) (where the biographies of the German speaking people is already in place).

### Quotes

![Quotes Screenshot](/CultureLabs-eG/era-translations/wiki/images/quotes.png)

The list of quotes of each interviewed witness, for example the [English translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/quotes.yml) or the [German translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/de/quotes.yml) (where the quotes of the German speaking people are already in place).


### Subtitles

![Subtitles Screenshot](/CultureLabs-eG/era-translations/wiki/images/subtitles.png)

Each interview consists of several clips and each of this clips has it’s own dedicated subtitles translation file.

For instance you can find the English translation of *Ana Zablatnik’s* third chapter (clip) on [locales/en/subtitles/ana-zablatnik/ana-zablatnik-03.yml](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/subtitles/ana-zablatnik/ana-zablatnik-03.yml).

The subtitle translation files do not only contain the actual subtitle translations, but also the title of the chapter/interview clip.

See [Guidlines for subtitle translations](Guidelines#yaml-file-translations) for more details.

### Transcription

![Transcription Screenshot](/CultureLabs-eG/era-translations/wiki/images/transcription.png)

The transcription will be **automatically generated** from the subtitle translations by simply concatenating the texts. In other words, there is nothing to actually translate.

**Important hint:** If you want to work on the „translation“ of the subtitles in the [interview language](#interview-languages), please have a look at the existing, but badly formatted, PDF-download version of the transcription on the English version of the ERA website. An example: If you want to translate *Erwin Schulz’s* subtitles into German, than please have a look at [PDF transcription](http://www.resistance-archive.org/downloads/transcripts/erwin-schulz-de.pdf), because this might safe you a lot of time.

### Images

![Image gallery Screenshot](/CultureLabs-eG/era-translations/wiki/images/images.png)

The titles and description of the additional image material from the interviewed witnesses, for example the [English translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/images.yml) or the [German translation](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/de/images.yml) (where the titles and descriptions of the German speaking people are already in place).


### Countries

The country translations are already complete, as they have been taken from  [i18n-country-translations project](https://github.com/onomojo/i18n-country-translations).

There is most likely no need to change anything.


### Project Partners

The names and short descriptions of the organizations which contributed to the ERA project.

See [locales/en/project_partners.yml](https://github.com/CultureLabs-eG/era-translations/blob/master/locales/en/project_partners.yml) for an example translation into English.

The translations of the project partners are displayed on the [About ERA page](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/about/what-is-era.en.html.markdown.erb).


### Resistance Movements

![Resistance Movements Screenshot](/CultureLabs-eG/era-translations/wiki/images/resistance-movements.png)

A brief historical overview and description of the resistance movements in Austria, France, Germany, Italy, Poland and Slovenia, for instance the [English translation of the french resistance movement](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/resistance/france.en.html.markdown.erb).


### About ERA

![About ERA Screenshot](/CultureLabs-eG/era-translations/wiki/images/about-what-is-era.png)

The About ERA page describes the concept of ERA and all the partners who have been involved in the project.

See English translation on [pages/about/what-is-era.en.html.markdown.erb](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/about/what-is-era.en.html.markdown.erb) as an example.

### Participate

![Participate Screenshot](/CultureLabs-eG/era-translations/wiki/images/participate.png)

The call for participation page, see [pages/participate/index.en.html.markdown](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/participate/index.en.html.markdown).

### Press, Imprint, Contact

Very short texts, see English translations as an example
- [pages/contact/index.en.html.markdown](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/contact/index.en.html.markdown)
- [pages/press/index.en.html.markdown](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/press/index.en.html.markdown)
- [pages/imprint/index.en.html.markdown](https://github.com/CultureLabs-eG/era-translations/blob/master/pages/imprint/index.en.html.markdown)




