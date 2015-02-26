Разбор [задачек по криптографии](https://github.com/xairy/mipt-ctf/tree/master/03-crypto).

# Простые задачки

## simple

В условии задачки приведен список двоичных чисел. Судя по тому, что они 8-битные, логично предположить, что каждое число - это символ в ASCII кодировке.

```
$ python
>>> a = '01100010 01101001 01100111 01011111 01100010 01110010 01101111 01110100 01101000 01100101 01110010 01011111 01101001 01110011 01011111 01110111 01100001 01110100 01100011 01101000 01101001 01101110 01100111 01011111 01111001 01101111 01110101'
>>> ''.join(map(lambda x: chr(int(x, 2)), a.split()))
'big_brother_is_watching_you'
```

## 46esab

Название задачки - это перевернутая строка 'base64'.
Попробуем развернуть строку из условия и раскодировать с помощью base64.

```
$ echo 'Kw2bvN2X5JXZ29VeyVmdflnclZ3Xzl2X0YTZzFmY' | rev | base64 --decode
base64_is_very_very_very_cool
```

## steps

В условии дано длинное шестнадцатиричное число четной длины.
Если разбить его на группы по два символа, то каждая группа будет числом, кодирующим один байт.
Сделаем это и преобразуем каждый байт в символ, в соответствии с ASCII кодировкой.

```
$ python
>>> a = '5647686c636d56666257463558324a6c58323168626e6c666333526c63484d3d'
>>> ''.join(map(lambda (x, y): chr(int(x + y, 16)), zip(a[::2], a[1::2])))
'VGhlcmVfbWF5X2JlX21hbnlfc3RlcHM='
```

Мы получили строку, которая заканчивается на символ '='.
Это типичная особенность base64.
Расшифруем.

```
>>> import base64
>>> b = ''.join(map(lambda (x, y): chr(int(x + y, 16)), zip(a[::2], a[1::2])))
>>> base64.b64decode(b)
'There_may_be_many_steps'
```

## caesar

Название задачки намекает, что строка была зашифрована шифром Цезаря.
Переберем все возможные сдвиги и для каждого из них выпишем результат дешифровки.

```
$ python
>>> a = 'Wkh_Txlfn_Eurzq_Ira_Mxpsv_Ryhu_Wkh_Odcb_Grj'
>>> import string
>>> def rotn(n):
...   from string import ascii_lowercase as lc, ascii_uppercase as uc
...   mapping = string.maketrans(lc + uc, lc[n:] + lc[:n] + uc[n:] + uc[:n])
...   return mapping
... 
>>> for n in xrange(26):
...   a.translate(rotn(n))
... 
'Wkh_Txlfn_Eurzq_Ira_Mxpsv_Ryhu_Wkh_Odcb_Grj'
'Xli_Uymgo_Fvsar_Jsb_Nyqtw_Sziv_Xli_Pedc_Hsk'
'Ymj_Vznhp_Gwtbs_Ktc_Ozrux_Tajw_Ymj_Qfed_Itl'
'Znk_Waoiq_Hxuct_Lud_Pasvy_Ubkx_Znk_Rgfe_Jum'
'Aol_Xbpjr_Iyvdu_Mve_Qbtwz_Vcly_Aol_Shgf_Kvn'
'Bpm_Ycqks_Jzwev_Nwf_Rcuxa_Wdmz_Bpm_Tihg_Lwo'
'Cqn_Zdrlt_Kaxfw_Oxg_Sdvyb_Xena_Cqn_Ujih_Mxp'
'Dro_Aesmu_Lbygx_Pyh_Tewzc_Yfob_Dro_Vkji_Nyq'
'Esp_Bftnv_Mczhy_Qzi_Ufxad_Zgpc_Esp_Wlkj_Ozr'
'Ftq_Cguow_Ndaiz_Raj_Vgybe_Ahqd_Ftq_Xmlk_Pas'
'Gur_Dhvpx_Oebja_Sbk_Whzcf_Bire_Gur_Ynml_Qbt'
'Hvs_Eiwqy_Pfckb_Tcl_Xiadg_Cjsf_Hvs_Zonm_Rcu'
'Iwt_Fjxrz_Qgdlc_Udm_Yjbeh_Dktg_Iwt_Apon_Sdv'
'Jxu_Gkysa_Rhemd_Ven_Zkcfi_Eluh_Jxu_Bqpo_Tew'
'Kyv_Hlztb_Sifne_Wfo_Aldgj_Fmvi_Kyv_Crqp_Ufx'
'Lzw_Imauc_Tjgof_Xgp_Bmehk_Gnwj_Lzw_Dsrq_Vgy'
'Max_Jnbvd_Ukhpg_Yhq_Cnfil_Hoxk_Max_Etsr_Whz'
'Nby_Kocwe_Vliqh_Zir_Dogjm_Ipyl_Nby_Futs_Xia'
'Ocz_Lpdxf_Wmjri_Ajs_Ephkn_Jqzm_Ocz_Gvut_Yjb'
'Pda_Mqeyg_Xnksj_Bkt_Fqilo_Kran_Pda_Hwvu_Zkc'
'Qeb_Nrfzh_Yoltk_Clu_Grjmp_Lsbo_Qeb_Ixwv_Ald'
'Rfc_Osgai_Zpmul_Dmv_Hsknq_Mtcp_Rfc_Jyxw_Bme'
'Sgd_Pthbj_Aqnvm_Enw_Itlor_Nudq_Sgd_Kzyx_Cnf'
'The_Quick_Brown_Fox_Jumps_Over_The_Lazy_Dog'
'Uif_Rvjdl_Cspxo_Gpy_Kvnqt_Pwfs_Uif_Mbaz_Eph'
'Vjg_Swkem_Dtqyp_Hqz_Lworu_Qxgt_Vjg_Ncba_Fqi'
```

В глаза сразу бросается строка 'The_Quick_Brown_Fox_Jumps_Over_The_Lazy_Dog', она и является флагом.

## start

Если внимательно прочитать исходный код программы, которая использовалась для шифрования, то можно заметить, что текст шифруется только с помощью первого символа ключа 'key'.

Напишем программу, которая дешифрует текст с помощью каждой из букв английского алфавита.

```
$ python
>>> f = open('start.dat', 'r')
>>> a = f.read()
>>> f.close()
>>> import string
>>> for c in string.lowercase:
...   ''.join(map(lambda x: chr(ord(x) ^ ord(c)), a))
... 
'Vc"%eNbEpce0'
'U`!&fMaFs`f3'
"Ta 'gL`Grag2"
"Sf' `Kg@uf`5"
'Rg&!aJfAtga4'
'Qd%"bIeBwdb7'
'Pe$#cHdCvec6'
'_j+,lGkLyjl9'
'^k*-mFjMxkm8'
']h).nEiN{hn;'
'\\i(/oDhOzio:'
'[n/(hCoH}nh='
'Zo.)iBnI|oi<'
'Yl-*jAmJ\x7flj?'
'Xm,+k@lK~mk>'
'Gr34t_sTart!'
'Fs25u^rU`su '
'Ep16v]qVcpv#'
'Dq07w\\pWbqw"'
'Cv70p[wPevp%'
'Bw61qZvQdwq$'
"At52rYuRgtr'"
'@u43sXtSfus&'
'Oz;<|W{\\iz|)'
'N{:=}Vz]h{}('
'Mx9>~Uy^kx~+'
```

После очень внимательного просматривания всех этих строк, можно заметить строку 'Gr34t_sTart!', которая и является флагом.

# Сложные задачки

## analyze

В условии задачи дается зашифрованный текст.
Предполагая, что он был зашифрован с помощью шифра простой замены, попробуем расшифровать его с помощью частотного анализа.

Вместо того, чтобы самим писать программу для подсчета частот символов в тексте, воспользуемся готовым полуавтоматическим решением (http://cryptoclub.math.uic.edu/substitutioncipher/frequency_txt.htm).

Скопируем какой-нибудь осмысленный фрагмент текста и нажмем 'Frequency Analysis'.
Нам посчитают частоты отдельных символов и диграфов и предложат самим выбрать варианты замены.

Далее задача сводится к внимательному вглядыванию в текст и попыткам распознать там знакомые английские слова по их фрагментам.
Для начала можно заменить наиболее часто встречающийся символ в зашифрованном тексте на букву 'e', эта замена почти всегда оказывается правильной.

В результате получим что-то типа:

![](images/crypto-analysis.png)

Если поискать в интернете по фрагменту этого текста, то сразу найдется его автор, William Shakespeare.