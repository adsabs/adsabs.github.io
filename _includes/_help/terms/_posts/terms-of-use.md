# {{ include.site }} Terms and Conditions of Use

Use of {{ include.site }} services implies that the user has read and agrees to the following terms and conditions:

1. Full-text articles and abstracts of papers available from {{ include.site }} databases are copyrighted by the respective publishers and are subject to all applicable copyright protection under the laws of the United States and other countries. The reproduction of full-text articles or abstracts requires express written permission from the publisher.

2. Individual users may download, store and print copies of such abstracts and articles for personal use only and provided that such copies are not sold or redistributed.

3. Users may not perform systematic downloads of articles, abstracts, or tables of contents for any purpose, whether commercial or not, without the written permission of {{ include.site }}. This includes indiscriminate, mass downloads of search results and the use of robots.

4. {{ include.site }} makes reasonable efforts to ensure that the contents of its archives are accurate. However, {{ include.site }} does not guarantee the completeness, accuracy or usefulness of its databases and search interfaces. {{ include.site }} is not to be considered liable for any delay, downtime, or other failure of performance in providing its services.

## Acknowledgements

If you wish to acknowledge the services provided by {{ include.site }} in a publication, kindly use a phrase such as the following:

> {% if include.ads %}This research has made use of the Astrophysics Data System, funded by NASA under Cooperative Agreement 80NSSC25M7105.{% else %}This research has made use of SciX, a scientific literature search and discovery platform, funded by NASA under Cooperative Agreements 80NSSC21M0056 and 80NSSC25M7105.{% endif %}

<hr>

# {{ include.site }} API Terms and Conditions of Use

The {{ include.site }} encourages the use of [its API]({% if include.ads %}../api{% else %}../api-scix{% endif %}) to create and release new and interesting ways to access and use the information held in our corpus and promotes tools made by the community, for the community.

However, to stop abuse of our systems, and to ensure {{ include.site }} runs smoothly for other users and developers, there are some rules and regulations that API developers must follow.

<hr>

Use of {{ include.site }} API implies that the developer has read and agrees to the following terms and conditions:

  1. Do not try to circumvent the restrictions placed on the API client tokens (e.g., rate limits and scopes) so that you can exceed your allowed quota of requests to our services. Contact us at <a href="mailto:{% if include.site == 'SciX' %}help@scixplorer.org{% else %}adshelp@cfa.harvard.edu{% endif %}">{% if include.site == 'SciX' %}help@scixplorer.org{% else %}adshelp@cfa.harvard.edu{% endif %}</a> if you believe you need your allowed daily quota of requests to our system increased. Generally, we are able to help you modify your scripts to access our API in a more efficient manner and remain within the standard quota. On rare occasions, as we deem necessary and with proper justification, we are able to grant exceptional and temporary quota increases within the limits of our legal publisher agreements. In any case, access cannot violate the rest of our API terms of use or create a risk for the reliability and stability of our system. Also, do not try to access content that has been restricted. If {{ include.site }} thinks you are trying to abuse its API in this way, we will have to block or delete your account.

  2. You won't try and reproduce the core experience that is given by {{ include.site }} and its services - instead your should give us feedback for your suggested changes. You also shouldn't redistribute any data you obtain from our services to third-parties.

  3. Much of the content in SciX, including abstracts, keywords, references and other bibliographic data, is provided to us by publishers under license agreements. Some of those agreements limit what users of SciX and the SciX API may do with that content. These restrictions apply in addition to the general terms above, whether you get records through the website or the API. In order to understand what restrictions apply, please inspect the "publisher" field for each record downloaded from our API or displayed in the SciX website.
     * _Openly licensed content._ Records and abstracts published under a Creative Commons license (CC-BY or CC0) may be reused under the terms of that license, including for text mining and AI training. Please credit the authors and the original publisher.
     * _Wiley._ Content from Wiley publications, may not be used with artificial intelligence tools. You may not use it to train, test or develop AI models, or to analyze, process or generate output with such tools. You may not upload or copy it into AI tools or services. This covers abstracts and bibliographic data as well as any other part of a record. It does not apply to Wiley content published under a CC-BY license.
     * _Taylor & Francis._ Content from Taylor & Francis publications may not be copied, printed or distributed systematically, in whole or in part, for any purpose.
     * _Emerald._ Content from Emerald publications may not be copied programmatically, recompiled or redistributed.
     * _IEEE._ Content from IEEE publications may not be used to extract data for, or to train or develop, artificial intelligence, machine learning or large language models. No rights are granted in INSPEC index terms that may appear in IEEE records.
     * _Springer._ Notwithstanding anything to the contrary in these terms, you are expressly prohibited from using Springer Nature content (or any part thereof) in connection with any Generative Artificial Intelligence System, including without limitation, to develop, train, program, improve, and/or enrich any such system or permit any third party to any of the foregoing. A "Generative Artificial Intelligence System" is any specialized subset of artificial intelligence designed to generate content, such as complex text, images, audio, or video, with varying degrees of autonomy. This does not apply to Springer Nature content published under a CC-BY license. Abstracts and full text of Springer Nature publications are not available through the SciX API.

  4. You won't try to create a partial or full copy of the data maintained and made available by the API, either by systematically downloading or crawling our content. If you need to download and store {{ include.site }} data returned by the API on a regular basis, you should contact us first.  Failure to do so will lead to the suspension or deletion of your account.

  5. You should expect that {{ include.site }} may change, or update the API periodically. Unfortunately, this could lead to some of your services not working due to backwards-incompatability issues, and you should handle this appropriately. Please pay attention to our [news posts]({% if include.ads %}{{ site.ads_base_url }}{% else %}{{ site.scix_base_url }}{% endif %}{% if include.ads %}/blog{% else %}/scixblog{% endif %}/) for possible information on API changes.

  6. It should be clear to you that if we suspect any abuse of an account that does not directly fall into the specific cases mentioned in the API terms of use, that we will still have to either suspend or delete your account. If this situation does arise, you will be notified with the e-mail address you used to sign-up with.

  7. If you feel that you do not agree with our API terms of use, then you should no longer access the API. By using the API, you are agreeing with the API terms of use outlined on this page.

  8. In the case of a dispute, we retain the possibility to share your contact information with other people who are affected by your use of the API, including users and providers of {{ include.site }} data.

  9. We encourage new applications, logos based on {{ include.site }}, and community content. As such, you acknowledge that we may use your name, logos, content, and information, including screenshots and video captures of your application, to demonstrate or feature your use of {{ include.site }} API, worldwide and royalty-free.

  10. To ensure our services run smoothly, and to build services based on usage from our developer community, you understand and acknolwedge that {{ include.site }} will collect certain private information about you. The information we collect is described in our [privacy policy]({% if include.ads %}../privacy/{% else %}../privacy-scix/{% endif %}), and if you do not agree with it, then you should stop using the {{ include.site }} API.

  11. As an API user, you and your application, should comply with all applicable laws or regulations. Do not violate any rights of any person, including but not limited to intellectual property rights, rights of privacy, or rights of personality.

Enjoy using {{ include.site }} API, and please let us know at <a href="mailto:{% if include.site == 'SciX' %}help@scixplorer.org{% else %}adshelp@cfa.harvard.edu{% endif %}">{% if include.site == 'SciX' %}help@scixplorer.org{% else %}adshelp@cfa.harvard.edu{% endif %}</a> if you come up with a new and interesting app!
