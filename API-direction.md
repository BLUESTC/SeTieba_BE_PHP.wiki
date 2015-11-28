<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=gb2312">
<meta name=Generator content="Microsoft Word 15 (filtered)">
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:宋体;
	panose-1:2 1 6 0 3 1 1 1 1 1;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;}
@font-face
	{font-family:"Calibri Light";
	panose-1:2 15 3 2 2 2 4 3 2 4;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;}
@font-face
	{font-family:Simsun;
	panose-1:0 0 0 0 0 0 0 0 0 0;}
@font-face
	{font-family:"\@宋体";
	panose-1:2 1 6 0 3 1 1 1 1 1;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin:0cm;
	margin-bottom:.0001pt;
	text-align:justify;
	text-justify:inter-ideograph;
	font-size:10.5pt;
	font-family:"Calibri",sans-serif;}
p.MsoTitle, li.MsoTitle, div.MsoTitle
	{mso-style-link:"标题 Char";
	margin-top:12.0pt;
	margin-right:0cm;
	margin-bottom:3.0pt;
	margin-left:0cm;
	text-align:center;
	font-size:16.0pt;
	font-family:"Calibri Light",sans-serif;
	font-weight:bold;}
p.MsoListParagraph, li.MsoListParagraph, div.MsoListParagraph
	{margin:0cm;
	margin-bottom:.0001pt;
	text-align:justify;
	text-justify:inter-ideograph;
	text-indent:21.0pt;
	font-size:10.5pt;
	font-family:"Calibri",sans-serif;}
span.Char
	{mso-style-name:"标题 Char";
	mso-style-link:标题;
	font-family:"Calibri Light",sans-serif;
	font-weight:bold;}
.MsoChpDefault
	{font-family:"Calibri",sans-serif;}
 /* Page Definitions */
 @page WordSection1
	{size:595.3pt 841.9pt;
	margin:72.0pt 90.0pt 72.0pt 90.0pt;
	layout-grid:15.6pt;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>

</head>

<body lang=ZH-CN style='text-justify-trim:punctuation'>

<div class=WordSection1 style='layout-grid:15.6pt'>

<p class=MsoTitle><span lang=EN-US>SeTieba API</span><span style='font-family:
宋体'>文档</span></p>

<p class=MsoNormal align=center style='text-align:center'><span
style='font-family:宋体'>最后编辑</span><span lang=EN-US>2015/11/28 by </span><span
style='font-family:宋体'>刘亚军</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>1.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>用户登录接口</span></p>

<p class=MsoNormal style='margin-left:21.0pt'><span lang=EN-US
style='font-size:14.0pt'>/api/auth&nbsp; POST</span></p>

<p class=MsoNormal style='margin-left:21.0pt'><span style='font-size:14.0pt;
font-family:宋体'>请求参数表</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>username</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>必选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>password</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>必选</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-left:21.0pt'><span style='font-size:14.0pt;
font-family:宋体'>返回格式</span><span lang=EN-US style='font-size:14.0pt'> JSON</span></p>

<p class=MsoNormal style='margin-left:21.0pt'><span style='font-size:14.0pt;
font-family:宋体'>数据样例</span><span lang=EN-US style='font-size:14.0pt'>&nbsp; //</span><span
style='font-size:14.0pt;font-family:宋体'>修改时间格式</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:11.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt;font-family:"Simsun",serif;
  color:black'>{&quot;errno&quot;:1,&quot;msg&quot;:&quot;wrong username or
  password&quot;}</span></p>
  </td>
 </tr>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:11.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;
  &quot;errno&quot;: 0,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;
  &quot;msg&quot;: &quot;login success&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;
  &quot;user&quot;: {</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;id&quot;: &quot;1&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;name&quot;: &quot;Yajun Liu&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;email&quot;: &quot;958132530@qq.com&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;avatar&quot;: null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;gender&quot;: null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;school_id&quot;: null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;tel&quot;: null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;birth&quot;: null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>//</span><span
  style='font-size:11.0pt;font-family:宋体'>修改为</span><span lang=EN-US
  style='font-size:11.0pt'>unix</span><span style='font-size:11.0pt;font-family:
  宋体'>时间戳</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;created_at&quot;: &quot;2015-11-23 06:30:42&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;updated_at&quot;: &quot;2015-11-27 12:09:57&quot;</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&nbsp;&nbsp;&nbsp;
  }</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>2.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>用户注册接口</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/register POST</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>请求参数</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>username</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>用户昵称</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>email</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>唯一邮箱</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>password</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>密码</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=76 valign=top style='width:56.75pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=449 valign=top style='width:337.05pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp; &quot;errno&quot;: 1,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp; &quot;msg&quot;: &quot;sorry,your
  email has been registered&quot;</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=76 valign=top style='width:56.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=449 valign=top style='width:337.05pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;
  &quot;errno&quot;: 0,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;
  &quot;msg&quot;: &quot;thanks for register in:Yajun Liu&quot;</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>3.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>获取热门帖子</span><span
lang=EN-US style='font-size:14.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/hotPosts &nbsp;GET</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>请求参数</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=262 valign=top style='width:196.8pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>limit</span></p>
  </td>
  <td width=263 valign=top style='width:197.0pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选，获取数量</span></p>
  </td>
 </tr>
 <tr>
  <td width=262 valign=top style='width:196.8pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>skip</span></p>
  </td>
  <td width=263 valign=top style='width:197.0pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选，翻页</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.05pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=57 valign=top style='width:42.5pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=468 valign=top style='width:351.25pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US>{</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:0,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;no
  error&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;hotSum&quot;:2,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;posts&quot;:[</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pid&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;uid&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;title&quot;:&quot;what
  is new???&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;subject_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;ba_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_at&quot;:1448711254,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;created_at&quot;:1448711254,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;updated_at&quot;:1448711254</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; },</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pid&quot;:2,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;uid&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;title&quot;:&quot;what
  is new 2???&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;subject_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;ba_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_at&quot;:1448711254,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;created_at&quot;:1448711254,</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;updated_at&quot;:1448711254</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</span></p>
  <p class=MsoNormal><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ]</span></p>
  <p class=MsoNormal><span lang=EN-US>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=57 valign=top style='width:42.5pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=468 valign=top style='width:351.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;msg&quot;:&quot;some
  error&quot;</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>4.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>发帖</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/post/create POST</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>请求参数</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>title</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>必选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>content</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>必选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>pics</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>at_users</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>subject_id</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>ba_id</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:20.9pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=38 valign=top style='width:1.0cm;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=510 valign=top style='width:382.7pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:0,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;success&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pid&quot;:1</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=38 valign=top style='width:1.0cm;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span style='font-size:14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=510 valign=top style='width:382.7pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;some
  error&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>5.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>获取帖子详情</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/post/{pid} &nbsp;GET</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>请求参数</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=263 valign=top style='width:197.0pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>pid</span></p>
  </td>
  <td width=262 valign=top style='width:196.8pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>url</span><span style='font-size:14.0pt;font-family:
  宋体'>参数，必选</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph><span lang=EN-US>{</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:0,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;success&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;post&quot;:{</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pid&quot;:1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;uid&quot;:1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;title&quot;:&quot;this
  is a post&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;content&quot;:&quot;this
  is really fun&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pics&quot;:null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;subject_id&quot;:1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;ba_id&quot;:1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;at_users&quot;:null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_at&quot;:1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;last_comment_id&quot;:1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;created_at&quot;:1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;updated_at&quot;:1448711254</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;msg&quot;:&quot;some
  error&quot;</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>6.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>获取帖子楼和评论</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/floorDetail GET</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>pid</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>必选</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>limit</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>可选，楼的最大数量</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>skip</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>楼翻页</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>返回数据样例</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph><span lang=EN-US>{</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;
  &quot;errno&quot;: 0,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;
  &quot;msg&quot;: &quot;success&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;
  &quot;floorSum&quot;: 2,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;
  &quot;floors&quot;: [</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  {</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;fid&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;uid&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;content&quot;: &quot;this is floor one&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;pics&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;at_users&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;created_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;updated_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;commentsSum&quot;: 2,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;comments&quot;: [</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  {</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;cid&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;from_id&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;to_id&quot;: 2,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;content&quot;: &quot;this is a comment&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;pics&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;at_users&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;created_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;updated_at&quot;: 1448711254</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  },</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  {</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;cid&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;from_id&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;to_id&quot;: 2,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;content&quot;: &quot;this is a comment&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;pics&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;at_users&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;created_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;updated_at&quot;: 1448711254</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  }</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  ]</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  },</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  {</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;fid&quot;: 2,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;uid&quot;: 1,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;content&quot;: &quot;this is floor one&quot;,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;pics&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;at_users&quot;: null,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;created_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;updated_at&quot;: 1448711254,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;commentsSum&quot;: 0,</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  &quot;comments&quot;: []</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  }</span></p>
  <p class=MsoListParagraph><span lang=EN-US>&nbsp;&nbsp;&nbsp; ]</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;msg&quot;:&quot;some
  error&quot;</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal><span lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>7.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>回复帖子</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/replyPost POST</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=264 valign=top style='width:197.85pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>pid</span></p>
  </td>
  <td width=261 valign=top style='width:195.95pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>回复帖子</span><span lang=EN-US style='font-size:14.0pt'>id</span></p>
  </td>
 </tr>
 <tr>
  <td width=264 valign=top style='width:197.85pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>content</span></p>
  </td>
  <td width=261 valign=top style='width:195.95pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>回复内容</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:0,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;success&quot;,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;floor&quot;:</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;fid&quot;:2,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;uid&quot;:1,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;content&quot;:&quot;this
  is floor one&quot;,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pics&quot;:null,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;at_users&quot;:null,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;created_at&quot;:1448711254,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;updated_at&quot;:1448711254,</span></p>
  <p class=MsoListParagraph style='text-indent:24.0pt'><span lang=EN-US
  style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;msg&quot;:&quot;post
  not exist&quot;</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>8.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>评论楼</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/comFloor</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>fid</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>评论的楼的</span><span lang=EN-US style='font-size:14.0pt'>id</span></p>
  </td>
 </tr>
 <tr>
  <td width=277 valign=top style='width:207.4pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>content</span></p>
  </td>
  <td width=277 valign=top style='width:207.4pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>评论内容</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>成功</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;errno&quot;:0,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;msg&quot;:&quot;success&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;comment&quot;:</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; {</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;cid&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;from_id&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;to_id&quot;:2,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;content&quot;:&quot;this
  is a comment&quot;,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;pics&quot;:null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;at_users&quot;:null,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;created_at&quot;:1448711254,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &quot;updated_at&quot;:1448711254</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:12.0pt'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; }</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:12.0pt'>}</span></p>
  </td>
 </tr>
 <tr>
  <td width=47 valign=top style='width:35.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>失败</span></p>
  </td>
  <td width=478 valign=top style='width:358.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>{</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;errno&quot;:1,</span></p>
  <p class=MsoNormal><span lang=EN-US style='font-size:11.0pt'>&quot;msg&quot;:&quot;floor
  not exist&quot;</span></p>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:11.0pt'>}</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>9.<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>删除帖子</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/post &nbsp;delete</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=263 valign=top style='width:197.0pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>pid</span></p>
  </td>
  <td width=262 valign=top style='width:196.8pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span style='font-size:
  14.0pt;font-family:宋体'>帖子</span><span lang=EN-US style='font-size:14.0pt'>id</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例略</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>10.<span style='font:7.0pt "Times New Roman"'>&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>删除楼</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/floor &nbsp;delete</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=263 valign=top style='width:197.0pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>fid</span></p>
  </td>
  <td width=262 valign=top style='width:196.8pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>id</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例略</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:-21.0pt'><span
lang=EN-US style='font-size:14.0pt'>11.<span style='font:7.0pt "Times New Roman"'>&nbsp;
</span></span><span style='font-size:14.0pt;font-family:宋体'>删除评论</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>/api/comments &nbsp;delete</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='margin-left:21.0pt;border-collapse:collapse;border:none'>
 <tr>
  <td width=263 valign=top style='width:197.05pt;border:solid windowtext 1.0pt;
  padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>cid</span></p>
  </td>
  <td width=262 valign=top style='width:196.75pt;border:solid windowtext 1.0pt;
  border-left:none;padding:0cm 5.4pt 0cm 5.4pt'>
  <p class=MsoListParagraph style='text-indent:0cm'><span lang=EN-US
  style='font-size:14.0pt'>id</span></p>
  </td>
 </tr>
</table>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
style='font-size:14.0pt;font-family:宋体'>数据样例略</span></p>

<p class=MsoListParagraph style='margin-left:21.0pt;text-indent:0cm'><span
lang=EN-US style='font-size:14.0pt'>&nbsp;</span></p>

</div>

</body>

</html>
