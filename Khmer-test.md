Khmer consonant shifter with ZWNJ test:

* U+179a 1784 17ca 17d2 179f 17b8 (B B C S V, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: KEEP GOOD
   - Uniscribe: [uni179A=0+715|uni1784=1+1465|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
    - harfbuzz (master): [uni179A=0+715|uni1784=1+1465|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
    - harfbuzz (khmer): [uni179A=0+715|uni1784=1+1465|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
 + KhmerOS: KEEP GOOD
   - Uniscribe: [uni179a=0+775|uni1784=1+1550|uni17ca=1@-50,0+0|uni179f.sub=1+775|uni17b8=1+0]
    - harfbuzz (master): [uni179a=0+775|uni1784=1+1550|uni17ca=1@-50,0+0|uni179f.sub=1+775|uni17b8=1+0]
    - harfbuzz (khmer): [uni179a=0+775|uni1784=1+1550|uni17ca=1@-50,0+0|uni179f.sub=1+775|uni17b8=1+0]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid388=0+675|gid257=1+1725|gid547=1+0|gid418=1+525|gid501=1+0]
    - harfbuzz (master): [gid388=0+675|gid257=1+1725|gid547=1+0|gid418=1+525|gid501=1+0]
    - harfbuzz (khmer): [gid388=0+675|gid257=1+1725|gid547=1+0|gid418=1+525|gid501=1+0]

* U+179a 1784 200c 17ca 17d2 179f 17b8 (B B Z C S V, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni179A=0+715|uni1784=1+1465|space=1+0|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
    - harfbuzz (master): [uni179A=0+715|uni1784=1+1465|space=1+0|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
    - harfbuzz (khmer): [uni179A=0+715|uni1784=1+1465|space=1+0|uni17CA.ms.high=1+0|uni17D2179F=1+675|uni17B8=1+0]
 + KhmerOS: SLIGHTLY IMPROVED
   - Uniscribe: [uni179a=0+775|uni1784=1+1550|space=1+0|uni17ca=1+0|uni179f.sub=1+775|uni17b8=1+0]
    - harfbuzz (master): [uni179a=0+775|uni1784=1+1550|space=1+0|uni17ca=1@-50,0+0|uni179f.sub=1+775|uni17b8=1+0]
    - harfbuzz (khmer): [uni179a=0+775|uni1784=1+1550|space=1+0|uni17ca=1+0|uni179f.sub=1+775|uni17b8=1+0]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid388=0+675|gid257=1+1725|gid3=1+0|gid547=1+0|gid418=1+525|gid501=1+0]
    - harfbuzz (master): [gid388=0+675|gid257=1+1725|gid3=1+0|gid547=1+0|gid418=1+525|gid501=1+0]
    - harfbuzz (khmer): [gid388=0+675|gid257=1+1725|gid3=1+0|gid547=1+0|gid418=1+525|gid501=1+0]

* U+179a 1784 17d2 179f 17ca 17b8 (B B S C V, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|uni17BB.low=1@0,100+0|uni17B8=1+0]
    - harfbuzz (master): [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|uni17BB.low=1@0,100+0|uni17B8=1+0]
    - harfbuzz (khmer): [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|uni17BB.low=1@0,100+0|uni17B8=1+0]
 + KhmerOS: KEEP GOOD
   - Uniscribe: [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|uni17bb=1@-125,-700+0|uni17b8=1+0]
    - harfbuzz (master): [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|uni17bb=1@-125,-700+0|uni17b8=1+0]
    - harfbuzz (khmer): [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|uni17bb=1@-125,-700+0|uni17b8=1+0]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid388=0+675|gid257=1+1725|gid418=1+525|gid514=1@-1050,0+0|gid501=1+0]
    - harfbuzz (master): [gid388=0+675|gid257=1+1725|gid418=1+525|gid514=1@-1050,0+0|gid501=1+0]
    - harfbuzz (khmer): [gid388=0+675|gid257=1+1725|gid418=1+525|gid514=1@-1050,0+0|gid501=1+0]

* U+179a 1784 17d2 179f 200c 17ca 17b8 (B B S Z C V, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: IMPROVED
    - Uniscribe: [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|space=1+0|uni17CA.lower=1+0|uni17B8.ms.high=1+0]
    - harfbuzz (master): [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|space=1+0|uni17BB.low=1@0,100+0|uni17B8=1+0]
    - harfbuzz (khmer): [uni179A=0+715|uni1784=1+1465|uni17D2179F=1+675|space=1+0|uni17CA.lower=1+0|uni17B8.ms.high=1+0]
 + KhmerOS: IMPROVED
   - Uniscribe: [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|space=1+0|uni17ca=1+0|uni17b8=1@0,300+0]
    - harfbuzz (master): [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|space=1+0|uni17bb=1@-125,-700+0|uni17b8=1+0]
    - harfbuzz (khmer): [uni179a=0+775|uni1784=1+1550|uni179f.sub=1+775|space=1+0|uni17ca=1+0|uni17b8=1@0,300+0]
 + Windows Khmer UI: IMPROVED
   - Uniscribe: [gid388=0+675|gid257=1+1725|gid418=1+525|gid3=1+0|gid547=1+0|gid503=1+0]
    - harfbuzz (master): [gid388=0+675|gid257=1+1725|gid418=1+525|gid3=1+0|gid514=1@-1050,0+0|gid501=1+0]
    - harfbuzz (khmer): [gid388=0+675|gid257=1+1725|gid418=1+525|gid3=1+0|gid547=1+0|gid503=1+0]

* U+179f 17ca 17d2 179a 17b9 1794 (B C S V S, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
    - harfbuzz (master): [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
 + KhmerOS: KEEP BAD
   - Uniscribe: [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17bb.alt=0+0|uni17b9=0@-25,0+0|uni1794=5+1550]
    - harfbuzz (master): [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=5+1550]
    - harfbuzz (khmer): [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=5+1550]
 + Windows Khmer UI: KEEP BAD
   - Uniscribe: [gid389=0+525|gid417=0+1875|gid514=0@330,10+0|gid505=0+0|gid350=5+1723]
    - harfbuzz (master): [gid389=0+525|gid417=0+1875|gid547=0+0|gid507=0+0|gid350=5+1723]
    - harfbuzz (khmer): [gid389=0+525|gid417=0+1875|gid547=0+0|gid507=0+0|gid350=5+1723]

* U+179f 200c 17ca 17d2 179a 17b9 1794 (B Z C S V S, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: IMPROVED
    - Uniscribe: [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17CA.lower=0+0|uni17B9.ms.high=0+0|uni1794=6+1425]
    - harfbuzz (master): [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17BB=0+0|uni17B9=0+0|uni1794=6+1425]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17CA.lower=0+0|uni17B9.ms.high=0+0|uni1794=6+1425]
 + KhmerOS: SLIGHTLY IMPROVED
   - Uniscribe: [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0+0|uni17b9=0@0,300+0|uni1794=6+1550]
    - harfbuzz (master): [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=6+1550]
    - harfbuzz (khmer): [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0+0|uni17b9=0@0,300+0|uni1794=6+1550]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]
    - harfbuzz (master): [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]
    - harfbuzz (khmer): [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]

* U+179f 17d2 179a 17ca 17b9 1794 (B S C V S, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
    - harfbuzz (master): [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni179F=0+1875|uni17BB=0+0|uni17B9=0+0|uni1794=5+1425]
 + KhmerOS: KEEP BAD
   - Uniscribe: [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17bb.alt=0+0|uni17b9=0@-25,0+0|uni1794=5+1550]
    - harfbuzz (master): [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=5+1550]
    - harfbuzz (khmer): [uni179a.sub.alt3=0+775|uni179f=0+2325|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=5+1550]
 + Windows Khmer UI: KEEP BAD
   - Uniscribe: [gid389=0+525|gid417=0+1875|gid514=0@330,10+0|gid505=0+0|gid350=5+1723]
    - harfbuzz (master): [gid389=0+525|gid417=0+1875|gid547=0+0|gid507=0+0|gid350=5+1723]
    - harfbuzz (khmer): [gid389=0+525|gid417=0+1875|gid547=0+0|gid507=0+0|gid350=5+1723]

* U+179f 17d2 179a 200c 17ca 17b9 1794 (B S Z C V S, example from SIL Mondulkiri)
 + SIL Mondulkiri Regular: IMPROVED
    - Uniscribe: [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17CA.lower=0+0|uni17B9.ms.high=0+0|uni1794=6+1425]
    - harfbuzz (master): [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17BB=0+0|uni17B9=0+0|uni1794=6+1425]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni179F=0+1875|space=0+0|uni17CA.lower=0+0|uni17B9.ms.high=0+0|uni1794=6+1425]
 + KhmerOS: SLIGHTLY IMPROVED
   - Uniscribe: [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0+0|uni17b9=0@0,300+0|uni1794=6+1550]
    - harfbuzz (master): [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0@-25,0+0|uni17b9=0@-25,300+0|uni1794=6+1550]
    - harfbuzz (khmer): [uni179a.sub.alt3=0+775|uni179f=0+2325|space=0+0|uni17ca=0+0|uni17b9=0@0,300+0|uni1794=6+1550]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]
    - harfbuzz (master): [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]
    - harfbuzz (khmer): [gid389=0+525|gid417=0+1875|gid3=0+0|gid547=0+0|gid507=0+0|gid350=6+1723]

* U+1794 17ca 17b8 1799 17c2 179a (B C V B V S, example from Unicode)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni1794=0+1425|uni17CA.lower=0+0|uni17B8.ms.high=0+0|uni17C2=3+715|uni1799=3+1950|uni179A=5+715]
    - harfbuzz (master): [uni1794=0+1425|uni17CA.lower=0+0|uni17B8.ms.high=0+0|uni17C2=3+715|uni1799=3+1950|uni179A=5+715]
    - harfbuzz (khmer): [uni1794=0+1425|uni17CA.lower=0+0|uni17B8.ms.high=0+0|uni17C2=3+715|uni1799=3+1950|uni179A=5+715]
 + KhmerOS: KEEP GOOD
   - Uniscribe: [uni1794=0+1550|uni17ca=0@-50,0+0|uni17b8=0@-50,300+0|uni17c2=3+775|uni1799=3+2325|uni179a=5+775]
    - harfbuzz (master): [uni1794=0+1550|uni17ca=0@-50,0+0|uni17b8=0@-50,300+0|uni17c2=3+775|uni1799=3+2325|uni179a=5+775]
    - harfbuzz (khmer): [uni1794=0+1550|uni17ca=0@-50,0+0|uni17b8=0@-50,300+0|uni17c2=3+775|uni1799=3+2325|uni179a=5+775]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid614=0+1723|gid503=0@377,0+0|gid531=3+750|gid379=3+2025|gid388=5+675]
    - harfbuzz (master): [gid614=0+1723|gid503=0@377,0+0|gid531=3+750|gid379=3+2025|gid388=5+675]
    - harfbuzz (khmer): [gid614=0+1723|gid503=0@377,0+0|gid531=3+750|gid379=3+2025|gid388=5+675]

* U+1794 17d2 179a 178f 17ba 1784 17a2 17ca 17b9 17c7 (B S B V B B C V S, example from Unicode)
 + SIL Mondulkiri Regular: KEEP GOOD
    - Uniscribe: [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|uni17BB=6+0|uni17B9=6+0|uni17C7=6+825]
    - harfbuzz (master): [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|uni17BB=6+0|uni17B9=6+0|uni17C7=6+825]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|uni17BB=6+0|uni17B9=6+0|uni17C7=6+825]
 + KhmerOS: KEEP GOOD
   - Uniscribe: [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|uni17bb=6@-50,0+0|uni17b9=6@-50,0+0|uni17c7=6+1050]
    - harfbuzz (master): [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|uni17bb=6@-50,0+0|uni17b9=6@-50,0+0|uni17c7=6+1050]
    - harfbuzz (khmer): [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|uni17bb=6@-50,0+0|uni17b9=6@-50,0+0|uni17c7=6+1050]
 + Windows Khmer UI: KEEP GOOD
   - Uniscribe: [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid513=6+0|gid505=6+0|gid541=6+766]
    - harfbuzz (master): [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid513=6+0|gid505=6+0|gid541=6+766]
    - harfbuzz (khmer): [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid513=6+0|gid505=6+0|gid541=6+766]

* U+1794 17d2 179a 178f 17ba 1784 17a2 200c 17ca 17b9 17c7 (B S B V B B Z C V S, example from Unicode)
 + SIL Mondulkiri Regular: IMPROVED
    - Uniscribe: [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|space=6+0|uni17CA.lower=6+0|uni17B9.ms.high=6+0|uni17C7=6+825]
    - harfbuzz (master): [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|space=6+0|uni17BB=6+0|uni17B9=6+0|uni17C7=6+825]
    - harfbuzz (khmer): [uni17D2179A=0+675|uni1794=0+1425|uni178F=3+1425|uni17BA=3+0|uni1784=5+1465|uni17A2=6+1395|space=6+0|uni17CA.lower=6+0|uni17B9.ms.high=6+0|uni17C7=6+825]
 + KhmerOS: IMPROVED
   - Uniscribe: [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|space=6+0|uni17ca=6+0|uni17b9=6@0,300+0|uni17c7=6+1050]
    - harfbuzz (master): [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|space=6+0|uni17bb=6@-50,0+0|uni17b9=6@-50,0+0|uni17c7=6+1050]
    - harfbuzz (khmer): [uni179a.sub=0+775|uni1794=0+1550|uni178f=3+1550|uni17ba=3@-50,0+0|uni1784=5+1550|uni17a2=6+1550|space=6+0|uni17ca=6+0|uni17b9=6@0,300+0|uni17c7=6+1050]
 + Windows Khmer UI: IMPROVED
   - Uniscribe: [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid3=6+0|gid547=6+0|gid507=6+0|gid541=6+766]
    - harfbuzz (master): [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid3=6+0|gid513=6+0|gid505=6+0|gid541=6+766]
    - harfbuzz (khmer): [gid389=0+525|gid350=0+1723|gid325=3+1725|gid509=3+0|gid257=5+1725|gid436=6+1725|gid3=6+0|gid547=6+0|gid507=6+0|gid541=6+766]
