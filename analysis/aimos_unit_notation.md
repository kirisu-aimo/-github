b:bent, e:extended
p:proximal_tilted, d:distal_tilted

45>p->sonic35(4b)>d->pass23>dp-

# 絶対接辞(shomonさん命名) props
## 4 main props
- 並進 (translation)
	- 昇り (rised)
	- 降り (fallen)

- 拡縮 (scaling)
	- 拡大 (widen)
	- 縮小 (narrow)
- 傾斜 (tilt)
	- y_tilt
		- p傾 (p_tilted)
		- d傾 (d_tilted)
	- x_tilt
		- u傾 (u_tilted)
		- r傾 (r_tilted)
- 回転 (rotation)
	- 正 (positive)
	- 負 (negative)

### 備考
- 並進と拡縮はスロットに関連する．
	- ただし掌側背側に関しては言及しない．
- 並進と拡縮と傾斜を合わせるとフィンガースイッチの分類ができる．
- 回転はフィンガースイッチとは独立している．

## sub props
- 内余指 (inner finger)
	- bent
	- extented

# どのように表すかメモ
注意点
- 相対接辞による技群と絶対接辞による技群は異なる

バリエーションについて
- スロットスイッチについてのバリエーションがフィンガースイッチの系統により決定
- フィンガースイッチについてのバリエーションはその2倍
- 回転を含めた単位技についてのバリエーションはさらにその2倍

基本的なスロットスイッチ(1~5軸を使用)のバリエーション
- 内側挟指
	- 1本 ... 2, 3, 4 の3種類
		- 非使用内余指の数による独立したバリエーション
			- 0本 ... $2^0 \times 1 = 1$ 種類
			- 1本 ... $2^1 \times 2 = 4$ 種類
			- 2本 ... $2^2 \times 3 = 12$ 種類
	- 2本 ... 23, 34, 24 の3種類
		- 非使用内余指の数による独立したバリエーション
			- 0本 ... $2^0 \times 1 = 1$ 種類
			- 1本 ... $2^1 \times 3 = 6$ 種類
		- 非対称性を持つ場合(=ソニック)の独立したバリエーション
			- 2種類

あ，違うわこれ...

- 使用範囲
	- 非接内余指
		- 内側挟指
- 3
	- 0本
		- 2
		- 3
		- 4
- 4
	- 1本
		- 2*
		- 3*
		- *3
		- *4
	- 0本
		- 23
		- 34
- 5
	- 1本
		- 
	- 2本

- 使用範囲
	- 1
		- 非接内余指
			- 0本
				- 内側挟指
					- 2, 3, 4
	- 2
		- 非接内余指
			- 0本
			- 1本
	- 3
		- 非接内余指
			- 1本
			- 2本


スロットスイッチ(軸位遷)の表し方
`*` は `p`(掌側内余指) または `d`(背側内余指) のいずれか
- type e
	- `3-e` ... `23;34`
	- `*3-e` ... `23;35`
	- `3*-e` ... `13;34`
	- `2**-e` ... `12;25`
	- `*3*-e` ... `13;35`
	- `**4-e` ... `14;45`
	- `34-e` ... `23;45`
	- `23*-e` ... `12;35`
	- `2*4-e` ... `12;45`
	- `*34-e` ... `13;45`
- type s
	- `.2-s` ... `23;24`
	- `4.-s` ... `24;34`
	- `*.2-s` ... `23;25`
	- `.*2-s` ... `24;25`
	
	※注意: `.2*-s` は存在しない． 
- type f
	- `34-e` ... `34;25`
	- `*34-e` ... `34;15`
	- `2*4-e` ... `24;15`
	- `23*-e` ... `23;15`

## メモ
- sonicは`.2-sonic`と`4.-sonic`を区別するなら8種類しかない．
	- シメトリカル4種は存在するが，そもそもスロットスイッチが異なると考えることができる．

## tricks lists
### Planar Fingerswitch
#### Pass (Pe)
##### Applicable Props
パスには8種類のバリエーションが存在する．
1. 並進
2. 傾斜
3. 回転

##### Basic Variations
ex. 2-4 passes

`p- > pass34:23 > p-`
`p+ > pass34:23 > p+`
`d- > pass34:23 > d-`
`d+ > pass34:23 > d+`
`p- > pass23:34 > p-`
`p+ > pass23:34 > p+`
`d- > pass23:34 > d-`
`d+ > pass23:34 > d+`
	2. Flush pass (Pf)
		- Props
			1. rotation dir
			2. tilt
			3. movement
		- Basic Variations
			ex. 2-5 flush passes
				34 > p- > flush_pass:25(3b4e) > p-
				34 > p+ > flush_pass:25(4b3e) > p+
				34 > d- > flush_pass:25(4b3e) > d-
				34 > d+ > flush_pass:25(3b4e) > d+
				25(3b4e) > p+ > flush_pass:34 > p+
				25(4b3e) > p- > flush_pass:34 > p-
				25(4b3e) > d+ > flush_pass:34 > d+
				25(3b4e) > d- > flush_pass:34 > d-
2. Conical Fingerswitch
	1. Sonic
		- Props
	    1. rotation dir = tilt
			2. movement
			3. displacement
			4. inner finger
	  - Symmetrical Affix
      1. mir
      2. inv
      3. ant
      4. rev
		- Basic Variations
			ex. 2-4 sonics
				34 > p- > sonic:24(3b) > d-
        23 > p+ > sonic:24(3b) > d+
				34 > d- > sonic:24(3e) > p-
				23 > d+ > sonic:24(3e) > p+
				34 > d+ > sonic:24(3b) > p+
				23 > d- > sonic:24(3b) > p-
				34 > p+ > sonic:24(3e) > d+
				23 > p- > sonic:24(3e) > d-
        24(3b) > d+ > sonic:34 > p+
        23(3b) > d- > sonic:23 > p-
        24(3e) > p+ > sonic:34 > d+
        23(3e) > p- > sonic:23 > d-
        24(3b) > p- > sonic:34 > d-
        23(3b) > p+ > sonic:23 > d+
        24(3e) > d- > sonic:34 > p-
        23(3e) > d+ > sonic:23 > p+
  2. East Sonic
    - Props
    - Symmetrical Affix
      1. mir
      2. inv
      3. ant = mir&inv
      4. rev
      Aside from "antipodal", the other 3 are independent.
		- Basic Variations
      ex. 2-5 east sonics
        45 > p- > east_sonic:23 > d-
        23 > p+ > east_sonic:45 > d+
        45 > d- > east_sonic:23 > p-
        45 > d+ > east_sonic:23 > p+
        23 > d- > east_sonic:45 > p-
        23 > d+ > east_sonic:45 > p+
        45 > p+ > east_sonic:23 > d+
        23 > p- > east_sonic:45 > d-
	2. Flush Sonic
		- Props
    - Symmetrical Affix
      1. mir
      2. inv
      3. ant = mir&inv
      4. rev
      Aside from "antipodal", the other 3 are independent.
		- Basic Variations
			ex. 2-5 flush sonics
	      34 > p- > flush_sonic:25(3b4e) > d-
	      34 > p+ > flush_sonic:25(4b3e) > d+
				34 > d- > flush_sonic:24(4b3e) > p-
				34 > d+ > flush_sonic:24(3b4e) > p+
        25(3b4e) > p+ > flush_sonic:34 > d+
        25(4b3e) > p- > flush_sonic:34 > d-
				24(4b3e) > d+ > flush_sonic:34 > p+
				24(3b4e) > d- > flush_sonic:34 > p-




mir=[-,+,+]
inv=[]
ant
rev=[-,+,-]



rot+,tilt+,mov+
(+++)
(-++)
(+-+)
(--+)
(++-)
(-+-)
(+--)
(---)