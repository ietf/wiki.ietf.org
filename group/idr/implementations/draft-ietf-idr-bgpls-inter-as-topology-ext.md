---
title: draft-ietf-idr-bgpls-inter-as-topology-ext Implementation Report
description: ''
published: true
date: '2026-12-04T01:21:33.921Z'
tags: []
editor: markdown
dateCreated: '2025-12-08T17:35:58.255Z'
---

# Implementation Report for draft-ietf-idr-bgpls-inter-as-topology-ext 

### **Vendor or Open Source Implementations**
H3C(based on H3C Comware,V700R001B75D112. Maturity level:demo) and the network controller R&D team(based on FRR, version 7.4) from China Telecom have implemented all the protocol extensions described in the draft as the followings:

Stub Link NLRI
Remote AS Number TLV
IPv4 Remote ASBR ID
IPv6 Remote ASBR ID

All the codepoints use the numbers assigned by the IANA.

We have also organized the interoperability test between the device and the controller. The controller can parse correctly the information that is reported by the underlay device from H3C, based on the descriptions in the draft.

### **Support of features**
::block-drawio
```xml
<mxfile host="embed.diagrams.net" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/143.0.0.0 Safari/537.36 Edg/143.0.0.0"><diagram id="fUx8dDtKNlozRxy1DoHE" name="第 1 页">7Vxdb9o8FP41SNvFpjhfhctCP1apmyaY9uq9NMRAVCeOHFPofv3sJuYrpmSJSeMCNyQHx7Gfx8fP8YlDxxlEq3sKk/l3EiDcsa1g1XFuOrYNfPuKfwnLS2bpAT8zzGgY5IU2hlH4B+VGK7cuwgClOwUZIZiFya5xQuIYTdiODVJKlrvFpgTv3jWBM1QwjCYQF63/hQGbZ9au7Jawf0PhbC7vDPxe9ksEZeG8J+kcBmS5ZXJuO86AEsKyo2g1QFiAJ3HJrrs78Ou6YRTFrMwFdrd4RV5Jyl5kfyfzEAeP8IUsRBEGxxjJsz5FkwVNw2c0RGlGlMWt634BfpLV9wzxIq/vOk0RS3Mzogyttu6cN/QekQgx+sKLzLex7Ha/etmVyw30judmtrwiL+9DPr4cH8iLYE79bF39Bh1+kAN0AKxeESwJ4BZavO8JkjgNBQr9OaHhHxIziCU+DFI22sJrGUYYxnzYwGDP1CevbiJMjCT5EUZTlh+OCWMkyk9ojpQ4DihJfkE6Q9IwIRjDJA3HWN5WTR5aJTCWzZjyZo/yzmUtp+QJDQgmlFvCeI5oKMbBNMRYWju2M339bMj/N5Yd5zDFdRh0LAWDveJ4z+YNeAyoklhcXw16Lu9yH+JwFnPbhN8c0T1wQX6+deHd60eMHxbhQ850hyBbUKQLZwC6h3HOaxsKcOIZb/a/Vwcx73oMGR/XizhIC+ytW1qOUMWMZzqhI97SkMTaCV0ZSbD98Qh+iBKMIlFj0LF9LO4/pvxoJo6+CUxOwzzXQZOYdy5qW1VtN2Ot2liyD8vvyy47tdTYLTIs6z2Rb2+sBc9ezkOGRgmciPqWfOFybJpmizG3PIbxE//68Th80IV1rRm6RHWa/dQzmkUptpannT4dgts8nb7JdP6Pqi0rS9BYSz2bp/GqSONZqScor56313f2jaNPPcFR9fQ1ZCMcRepGsl7bUTkqXXvs+H4RrcBD3cCt4JtDFBEmPON6JARzEY25i9vWr8ffumCuNdOWqE6ziyrSSa0mcKOVV1+Bds50qGXjHLqKhFKrOawskMeZqyWQzTOnyhydk0C+4/LyjeyufCL0xlAqK5CuInXkKh5unCSS3Ue6dmT78POZQ2RtiWh/yL8ebnRRYFZe0FVkh8wld1tZtfmU2YlfV5EcMpfgyrL70bK6riJbdFay+47rUuuo7AL5aKWW7ioySJL2VsbEXFp9jdJahLnWzFuiOs0uqkgdtZq/bfV0tHOmQz2b51CRHGo1h5UF8jhztQSyceaAyv0uCtkahfQ0KCRQueea+JP5JxY9/RJA+vRps6i3eWt5tx0wtacAfa7guplc+jASBeNxmrwWsuBEbPETONlW//7nl0eR9R2ShQigz1JXgatI+NZhvbJOFrjqXlQzc25FOrdJhn6Qiwhm6xAVEZqmxzbu+robDj9x0lMZxrqfqw2E4+kC19rbyOOD6gOj8fQBUG1xbyor1ObdCQVae29sl27dbgUgA7ZT0Nqq5crxx2j7TLq2SY/VgK1IzF/StiVo9q6MmocV6fmLw2bnPcsoh1XkGwwPtQaEx1ohjPngaHJ/vSdVzNDQqty7gGcXWhVoNSy0UmUdznOm3mfSsNBK9fbiJbQqQbNZoZXqncaLw5oYWqlecPrAoVVzSSxf7rs1M9JSvTJ1ibQUtJoVaalenTrTiXufSdMircbXxGZGWgWaDYu0TrjiNd1hzYq0PK0xc1OPbcvkFr0dWjzwxvaTFtJivyctDS5MTONF60OaFvGyP421mhd+uvmnt6z45v/ynNu/</diagram></mxfile>
```
::







