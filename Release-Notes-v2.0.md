__in statu nascendi!__

# Changes 

1. New rule indexing via a generalised trie that makes speech string computation up to 10 times faster.

2. New Multi-axis constraint system for rule definition to support addition rule sets, multi-modality, localisation etc.

2. New grammar data structure for the uniform treatment of administrative information during rule dispatch, such as grammatical cases, corrections, font information, etc.

3. Prosody markup support for Audio CSS, Sable, SSML, VoiceXML. 

6. Enhanced semantic recognition and handling of two dimensional structures, like equation systems, multi-line formulas, etc.

4. [Emacspeak](http://emacspeak.sourceforge.net/) support. See also the release notes for [Emacspeak v46.0](http://emacspeak.sourceforge.net/releases/release-46.0.html) for details.

4. ***Uses semantic interpretations by default.*** This a change of behaviour from v1.x.x!

4. Improved build system with ``npm install`` using latest ``closure`` version (without NTI). 

5. Removes deprecated API functions ``processExpression`` and ``processFile``.

6. Various bug fixes.

# Acknowledgements 

A number of organisations provided funding and support for the continuing development of SRE. In particular, thanks to
* the [Mozilla Foundation](https://www.mozilla.org/en-US/foundation/) for funding work on data structure improvements under the [MOSS](https://www.mozilla.org/en-US/moss/) scheme.
* [Benetech](https://benetech.org) for funding work on multi-line equations and two dimensional layout with a [Diagram Center](http://diagramcenter.org/) grant.
* [AMS](https://ams.org) and the [MathJax consortiumn](https://mathjax.org) for continuing financial and logistical support.

Also thanks to the following individuals for contributions, testing, feedback and encouragement:

Peter Krautzberger and Davide Cervone (MathJax), TV Raman (Emacspeak), Sue-Ann Ma and Anh Bui (Benetech), Jamie Teh (NVDA).
