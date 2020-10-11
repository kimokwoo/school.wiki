**사용되는 리소스파일**

layout: activity_intro.xml, row_intro(CustomPagerAdapter의 레이아웃 파일<br>
anim: anim_rotaion.xml : 비행기가 360도 회전하는 에니메이션<br>
drawable: step03_01, step03_02, step03_03, step02_04, dot_select, dot_normal<br>
color:color_427BD1<br>

**자바파일**<br>
Main.activity.Intro.java<br>

import 파일<br>
app.config.iConfig.java  - 각종 상수등이 저장되어 있는 인터페이스 파일<br>
adapter.item.IntroItem  - 인트로에 문구와 그림파일의 매칭을 저장한 데이터 클래스 파일<br>
school.adapter.CustomPagerAdapter - 화면의 사용자 뷰페이져를 정의한 파일<br>
