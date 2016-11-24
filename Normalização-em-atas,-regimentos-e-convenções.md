...

* símbolo deg: 1º
* espaço formatado: desformatar
* formatação vazia: remover
* separador e alinhador de parágrafos (para facilitar revisão em código)
* uso indevido do hífen: em "frase - frase" usar " – ", etc.
* desgrudar parêntesis em frases: por exemplo "50%(cinquenta porcento)"

```
        $xml = preg_replace('#(\d)(?:°|<sup>o</sup>)#iu', '$1º', $xml);
        $xml = preg_replace('#<([bi])>\s+</\1>#uis',    ' ', $xml); // ex. <b> </b>
        $xml = preg_replace('#\s+</i>#uis',    '</i> ', $xml); // sp para fora
        $xml = preg_replace('#<i></i>|<b></b>#uis', '', $xml);
        $xml = preg_replace('#</i><i>|</b><b>#uis', '', $xml); // contiguos
        $xml = preg_replace('#<([bi])>\s+</\1>#uis',    ' ', $xml); // ex. <b> </b>
        $xml = preg_replace('#\s*(</p>)\s+#uis',    "\$1\n", $xml); // par beauty
        $xml = preg_replace('#\s+\-\s+#uis',        ' – ', $xml);
```