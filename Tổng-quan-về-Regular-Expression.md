	# Giới thiệu Regular Expression:

Regular expression (Regex) chính là một chuỗi kí tự đặc biệt dùng cho việc mô tả một mẫu tìm kiếm.
Ví dụ sau sẽ minh họa một vài đặc tả để làm rõ Regex:
*	Chuỗi kí tự `car` trong bất kì ngữ cảnh nào như `car`, `cartoon`, `bicarbonate`
*	Chuỗi kí tự `car` khi nó xuất hiện cô lập.
*	Chuỗi kí tự `car` được đi trước bởi `blue` or `red`.

Regular expression có thể phức tạp hơn những ví dụ này.
Regular expression được sử dụng rất nhiều trong các text editors và các ngôn ngữ lập trình để tìm kiếm và thao tác trên văn bản dựa trên các mẫu. 
Thêm một ví dụ về cấu trúc, Regex “\bex” có thể sử dụng để tìm kiếm tất cả chuỗi ”ex” xuất hiện sau biên của từ (word boundaries) kí hiệu bởi \b. Trong hai chuỗi “Texts for experts”, \bex tìm được chuỗi phù hợp “ex” trong “experts” nhưng không phù hợp trong “Texts” bởi vì “ex” trong Texts xuất hiện bên trong của từ chứ không phải sau biên của từ.
Một regular expression cũng được gọi là một mẫu, nó mô tả cho tập các chuỗi kí tự. Nó được sử dụng để diễn tả một cách ngắn gọn một tập mà không cần phải liệt kê tất cả các thành phần. Ví dụ tập chứ ba chuỗi “”Handel”, “Händel”, “Haendel” có thể được mô tả bởi mẫu H(ä|ae?)ndel.
⇒Nói tóm lại, regular expression đơn giản là một mẫu dùng để tìm kiếm, thay thế và trích 1 chuỗi từ các dạng phức tạp của nó.
II.	Những pattern đơn giản:
1.	Những cú pháp cơ bản:
-	Hầu hết những kí tự đơn giản sẽ phù hợp với chính nó. VD: regex “test” sẽ bằng với “test”.
-	Có một vài trường hợp ngoại lệ của qui tắc này, một vài kí tự đặc biệt, nó không phù hợp với chính nó. Thay vào đó, nó báo hiệu cho một chuỗi khác có  thể phù hợp. Đây là danh sách đầy đủ các siêu kí tự: 
.	^	$	*	+	?	{	[	]	\	| 	( 	) 

-	Siêu kí tự chúng ta sẽ nhìn thấy đầu tiên đó là “[” và “]”. Chúng được dùng để xác định một dãy kí tự. Trong “[ ]” có thể là một kí tự riêng lẻ hay có thể là một dãy kí tự được xác định bằng cách truyền vào 2 kí tự và dấu “-”. VD: [abc] sẽ phù hợp với “a” hoặc “b” hoặc “c”. [abc] cũng giống với [a-c]

-	Siêu kí tự không hoạt động trong “[ ]”. VD: [abc$] sẽ phù hợp với “a”, ”b”, “c”, hoặc “$”.

-	Chúng ta có thể làm cho các kí tự là phù hợp nếu nó không ở trong “[ ]” bởi “^”. Siêu kí tự “^” phải được đặt ở kí tự đầu tiên trong “[ ]”, nếu ở các vị trí khác nó sẽ có ý nghĩa như một kí tự bình thường. VD: [^5] sẽ phù hợp với tất cả kí tự nào khác 5. Nếu đứng bên ngoài “[ ]” thì siêu kí tự “^” đại diện cho đầu dòng và đầu chuỗi.

-	Có lẽ siêu kí tự quan trọng nhất chính là “\”. Trong Python String, “\” có thể theo sau bởi nhiều kí tự khác nhau để đánh dấu cho những chuỗi đặc biệt. Ngoài ra nó còn được sử dụng để thoát tất cả các siêu kí tự.

-	Một vài chuỗi  đặc biệt bắt đầu với “\” trình bày cho một tập các kí tự được định nghĩa lại: tập số, tập kí tự, tập kí tự không hiển thị (phụ thuộc LOCALE và UNICODE)

•	\d: phù hợp với tất cả số nhị phân nào, nó tương đương với [0-9].
•	\D: phù hợp với tất cả kí tự trừ số, nó tương đương [^0-9].
•	\s: phù hợp với tất cả kí tự khoảng trắng, nó tương đương [  \t\n\r\f\v]
•	\S: phù hợp với tất cả kí tự không phải khoảng trắng, nó tương đương
[^  \t\n\r\f\v]
•	\w : phù hợp với tất cả các kí tự vừa là chữ vừa là số, nó tương đương      [a-zA-Z0-9_]
•	\W: phù hợp với tất cả kí tự không phải là chữ và cũng k phải là số, nó tương đương [^a-zA-Z0-9_]
•	\b: tương ứng với biên của từ.
•	\A: đại diện cho kí tự đầu chuỗi.
•	\Z: đại diện cho kí tự cuối chuỗi.
•	\n: đại diện cho dấu xuống hàng.
•	\t:  đại diện cho tab.
•	\r: đại diện cho về đầu dòng.
•	\number: tương đương nội dung của một group có số thứ tự là number. Group được đánh thứ tự từ 1.
Vd: “(.+)  \1” phù hợp 'the the' hoặc '55 55', nhưng không phù hợp 'the end'

-	Siêu kí tự “.” phù hợp với tất cả ngoại trừ kí tự xuống dòng.

-	Siêu kí tự “$” biểu thị cuối dòng và cuối chuỗi.VD: “c$” phù hợp với kí tự “c” cuối trong chuỗi.

-	Siêu kí tự “|”: cho phép chúng ta tùy chọn những nội dung phù hợp. VD: “dog|cat|chicken”

-	Siêu kí tự “?”: cho phép có hay không nội dung đứng trước nó trong chuỗi. VD: “colou?r” có thể phù hợp với “colour” và “color”

-	Siêu kí tự “*”: thay thế cho nội dung đứng trước nó từ 0 đến nhiều lần.

-	Siêu kí tự “+”: thay thế cho nội dung đứng trước nó từ 1 đến nhiều lần.

-	Siêu kí tự “{ }” 
•	“{m, n}”: thể hiện sự lặp đi lặp lại ít nhất m lần nhưng nhỏ hơn n lần của nội dung đứng trước nó.
•	“{n}”: phải lặp đi lặp lại n lần
•	“{n,}”: phải lặp đi lặp lại ít nhất n lần, không giới hạn số lần xuất hiện tối đa.
•	“{1}”: tương đương siêu kí tự “+”
•	“{0, 1}”: tương đương siêu kí tự “?”
•	“{0, }”: tương đương siêu kí tự “*”

2.	Những cú pháp mở rộng:
a.	Cấu trúc thay thế:
<cau_truc_1>|<cau_truc_2>|[<cau_truc_3>[...]]
VD: a|b|c|d tương đương với [abcd], nên dùng [abcd] hơn để tối ưu tốc độ xử lý.

b.	Đầu cuối dòng, đầu cuối chuỗi.
-“^”: biểu thị cho đầu dòng, đầu chuỗi.
-“$”: biểu thị cho cuối dòng, cuối chuỗi.
VD: biểu thức “d$” tìm kí tự “d” ở cuối dòng, “^d” tìm kí tự “d” ở đầu dòng.


c.	Gom nhóm:
Khi muốn tìm một chuỗi kí tự phức tạp và ta muốn trích xuất một hay nhiều phần từ kết quả tìm được thì ta gom nhóm chúng lại trong các “()”.
VD: biểu thức (hello).+(world) khi kiểm tra với dữ liệu “hello my world”thì kết quả sẽ gồm có ba nhóm:
- Nhóm 0: hello my world
- Nhóm 1: hello
- Nhóm 2: world

Một số trường hợp đặt biệt như ta có thể gom nhóm lồng nhau nhiều cấp (nhóm 1(nhóm 2)) (nhóm 3). Chú ý không nên sử dụng quá nhiều nhóm lồng nhau sẽ gây khó khăn khi xác định giá trị từng nhóm và khó sửa đổi biểu thức sau này.

d.	Bỏ qua một nhóm:
Chúng ta có thể gom nhóm đề lấy giá trị trả về và cũng có thể gom nhóm để xác định nhóm đó không cần phải lưu giá trị trả về nhằm tối ưu tốc độ xử lý bằng cách thêm “?:” liền sau dấu “(” của nhóm đó.
(?:biểu thức 1 | biểu thức 2)

e.	Cấu trúc (?=...): 
Sẽ phù hợp với nội dung đứng trước nó nếu ... phù hợp với phần đứng sau của nội dung. VD: “Isaac (?=Asimov)” chỉ phù hợp với “Isaac  “ nếu “Isaac  ” được theo sau bởi “Asimov”

f.	Cấu trúc (?!...):
Ngược lại với cấu trúc “(?=...)”. VD: “Isaac (?=Asimov)” chỉ phù hợp với “Isaac  “ nếu “Isaac  ” không được theo sau bởi “Asimov”

g.	Cấu trúc (?#...):
Nội dung trong “()” sẽ được bỏ qua(dùng để comment)

III.	Sử dụng Regular Expression trong Python

Module “re” trong Python cung cấp một công cụ mạnh mẽ cho phép chúng ta áp dụng regular expression để giải quyết các vấn đề phức tạp.
1.	Biên dịch Regular Expression:

Regular expression được compile vào RegexObject. RegexObject có rất nhiều phương thức cho phép thực hiện các xử lý của Regex.

>>> import re
>>> p = re.compile('ab*')
>>> print p
<re.RegexObject instance at 80b4150>

re.compile() cho phép có thêm tham số flag để enable một số đặc điểm đặc biệt hay thay đổi một số về cấu trúc.
>>> p = re.compile('ab*', re.IGNORECASE)

2.	Sử dụng backslash:

Để sử dụng Regex trong module “re”, chúng ta nên chuyển Regex sang Raw string vì siêu kí tự “\” đụng độ với “\” trong Python.

3.	Kiểm tra sự phù hợp:

Sau khi compile một Regex chúng ta sẽ có được một đối tượng RegexObject. Đối tượng này có một vài phương thức và thuộc tính. Chúng ta sẽ đi vào xem xét một số đặc điểm quan trọng.
•	match(): nếu có 0->n kí tự từ đầu chuỗi phù hợp với Regex thì sẽ trả về một MatchObject, trả về None nếu không phù hợp với Regex.
>>> p = re.compile('[a-z]+')
>>> p.match("")
>>> print p.match("")
None
>>> p.match("")
>>> print p.match("")

•	search(): tìm tất cả các vị trí trong chuỗi xem có bất cứ chuỗi nào phù hợp với Regex hay không. Nếu có trả về một MatchObject và trả về None nếu không phù hợp với Regex.

p = re.compile("hel+o")
print p.search("hellllllo")
<_sre.SRE_Match object at 0x0165D090>

•	findall(): tìm tất cả các chuỗi phù hợp với Regex và trả về một list chứa danh sách các chuỗi con này.

•	finditer(): tìm tất cả các chuỗi phù hợp với Regex và trả về một iterator.

•	MatchObject có một số phương thức và thuộc tính quan trọng.

•	group(): trả về chuỗi phù hợp với Regex.
•	groups(): trả về một tuple chứa tất cả các group con.
•	pos: vị trí đầu tiên trong chuỗi, nơi mà Regex engine tìm thấy sự phù hợp.
•	endpos: vị trí trong chuỗi, nơi mà Regex engine dừng lại.
•	re: trả về RegexObject được sử dụng.
•	string(): trả về String được sử dụng.
•	start(): trả về vị trí đầu tiên của chuỗi phù hợp với Regex.
•	end(): trả về vị trí kết thúc của chuỗi phù hợp với Regex.
•	span(): trả về một tuple chứa các vị trí (start, end) của chuỗi phù hợp với Regex.
>>> m = p.match( 'tempo')
>>> print m
<_sre.SRE_Match object at 80c4f68>
>>> m.group()
'tempo'
>>> m.start(), m.end()
(0, 5)
>>> m.span()
(0, 5)

•	Chúng ta có thể kiểm tra giá trị trả về của match() hoặc search().

p = re.compile( ... )
m = p.match( 'string goes here' )
if m:
    print 'Match found: ', m.group()
else:
    print 'No match'

4.	Những chức năng ở mức độ module:

Chúng ta không cần sử dụng RegexObject mà vẫn gọi được match(), search(), sub()...một cách trực tiếp từ module “re”. Cách sử dụng tương tự với RegexObject.

>>> print re.match(r'From\s+', 'Fromage amk')
None	
>>> re.match(r'From\s+', 'From amk Thu May 14 19:12:10 1998')
<re.MatchObject instance at 80c5978>

Tùy thuộc vào số lần sử dụng Regex mà chúng ta sẽ chọn cách sử dụng các chức năng này một cách phù hợp.



5.	Cờ biên dịch:

Như chúng ta đã đề cập từ đầu về việc compile một Regex. Một số cờ tùy chọn cho phương thức re.compile().

•	DOTALL, L: làm cho “.” phù hợp với tất cả các kí tự, bao gồm cả những hàng mới.
•	IGNORECASE, I: bỏ qua sự phân biệt giữa kí tự hoa và thường.
•	MULTILINE, M: làm cho chuỗi có thể multiline matching, ảnh hưởng “^” và “$”. Sử dụng cờ này làm cho “^” phù hợp với vị trí bắt đầu của một chuỗi,cả trên đầu mỗi dòng. Tương tự với vị trí kết thúc chuỗi “$”.
•	VERBOSE, X: cho phép viết một Regex rõ ràng hơn. Tất cả các khoảng trắng trong Regex được bỏ qua ngoại trừ có “\” đứng trước. Nó còn cho phép chúng ta viết các comments vào trong Regex.

charref = re.compile(r"""
 &[#]		     # Start of a numeric entityreference
 (
  [0-9]+[^0-9]      # Decimal form
  | 0[0-7]+[^0-7]   # Octal form
  | x[0-9a-fA-F]+[^0-9a-fA-F] # Hexadecimal form
)
""", re.VERBOSE)

6.	Chỉnh sữa chuỗi:

RegexObject có nhiều phương thức cho phép chỉnh sữa chuỗi.

•	split(): tách chuỗi thành một list, tách ở các vị trí chuỗi phù hợp với Regex.

>>> p = re.compile(r'\W+')
>>> p.split('This is a test, short and sweet, of split().')
['This', 'is', 'a', 'test', 'short', 'and', 'sweet', 'of', 'split', '']
>>> p.split('This is a test, short and sweet, of split().', 3)
['This', 'is', 'a', 'test, short and sweet, of split().']

•	sub(): tìm tất cả chuỗi con phù hợp với Regex và thay thế chúng bởi một chuỗi khác.

>>> p = re.compile( '(blue|white|red)')
>>> p.sub( 'colour', 'blue socks and red shoes')
'colour socks and colour shoes'

Có thể thêm vào tham số count để xác định số lần lặp tối đa

>>> p.sub( 'colour', 'blue socks and red shoes', count=1)
'colour socks and red shoes'

•	subn(): tương tự sub() nhưng trả về tuple 2 phần tử gồm giá trị mới và số lần lặp.


IV.	Case study:

1.	Email address:

Một số địa chỉ email thông dụng.

import re
pattern = r"\b([a-zA-Z0-9_%+-][^ ])+@[a-zA-Z0-9]+\.[a-zA-Z]{2,4}\b"
email =raw_input("Dia chi email: ")
p = re.compile(pattern)
m = p.match(email)
if m:
    print "Correct"
else:
    print "Wrong"

2.	Date

Kiểu ngày theo dd/mm/yyyy.

import re
pattern = r"\b(0[1-9]|3[01]|[12][0-9])[/](0[1-9]|1[012])[/](19|20)\d\d\b"
email =raw_input("Nhap ngay: ")
p = re.compile(pattern)
m = p.match(email)
if m:
    print "Correct"
else:
    print "Wrong"


3.	Kiểu số float:

import re
pattern = r"^[-+]?[0-9]*\.?([0-9]+)?([eE][-+]?[0-9]+)?$"
email =raw_input("Nhap so float: ")
p = re.compile(pattern)
m = p.match(email)
if m:
    print "Correct"
else:
    print "Wrong"








V.	Tài liệu tham khảo:

[1] Regular expression HOW TO
[2] Regular-Expressions.info
[3] www.wikipedia.com
[4] Python manuals
