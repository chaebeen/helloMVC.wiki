index.jps파일이 실행되면 home서블릿으로 ?action뒷부분이 파라미터로 넘어간다. 
home서블릿이 실행되면 클릭한 하이퍼링크에 따라 action이라는 파라미터가 login이면 loginForm으로,  register이면 registerForm으로 넘어가 그에 해당하는 페이지로 forwarding된다. 그외에는 error메시지를 출력한다.
login을 클릭하면 view파일안에 loginForm의 내용이 화면에 보이게 된다. 거기서 아이디와 비밀번호를 입력하면 doLogin으로 이동한다. 
doLogin으로 넘어가면 DoLogin.java에 doPost메소드가 수행이되어 request객체에 정보가 들어간다. 이때 전달방식을 get으로 하면 url가 표시되므로 반드시 post로 설정해야 한다.
register를 클릭했을때도 마찬가지로 view파일안에 registerForm의 내용이 화면에 보여진다. CustomerService클래스안에 checkCustomer메소드는 이미 가입되어있는지를 확인한다. addCustomer은 가입정보를 저장하는 생성자이고 findCustomer은 사용자를 찾는 메소드이다. CustomerService는 싱글톤으로 객체를 하나만 생성하여 여러 서블릿(로그인, 회원가입)에서 공유한다. 