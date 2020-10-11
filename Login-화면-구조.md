이 페이지는 추후 회원가입, 비번을 잃어버렸을 경우 화면으로 확장하는 것을 대비하여 프레그먼트 구조로 감.<br>

**사용되는 리소스파일**

layout: activity_login.xml, <br>

drawable: logig_bg , login_bt_back, btn_white_round, btn_ff7200<br>

**자바파일**<br>
Main.activity.Login.java<br>

**import 파일**<br>

app.config.Config  - 로그인이 되어있는지 검사하는 용도<br>
app.config.iConfig<br>
dialog.CDialog - 사용자정의 다이얼로그를 이용하기 위한 파일 <br>
dialog.CDialogReturnItem - 다이얼로그에서 받은 정보를 저장하기 위한 데이터 클래스<br>
school.item.LoginItem - LoginResponse중에 순수한 회원의 정보 만을 저장하기 위한 데이터 클래스<br>
school.item.LoginResponse - 로그인후 웹에서 로그인 정보를 받아와서 저장하기 위한 데이터 클래스<br>
util.NetworkUtils - 외부 웹서버와 접속하기 위해 네트워크와 연결을 관리하는 파일<br>
Main.activity.OnFragmentClickListener - 프레그먼트를 클릭했을때 사용하는 인터페이스<br>
Main.activity.OnFragmentReplaceListener - 프래그넌트를 이동할 경우 사용하는 인터페이스<br>

**프레그먼트 1**

java 파일 : school.fragment.LoginFragment<br>
layout 파일 : fragment_login<br>
사용자 정의 EditText사용 : ClearEditText<br>