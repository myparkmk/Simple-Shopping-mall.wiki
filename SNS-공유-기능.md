SNS 공유기능은 해당 페이지의 URL 주소를 공유하는 것입니다.
SNS 공유기능을 구현하기 위해서 각 SNS의 공유 주소를 저장해 놓아야 합니다.
그렇기 위해 function toSNS 를 생성하고 parameter로 (sns_name, strTitle, strURL)을 사용했고
var snsArray로 각 배열마다 sns의 주소와 공유할 제목, sns 이름을 저장했습니다.
ex> snsArray['twitter'] = "http://twitter.com/home?status=" + encodeURIComponent(strTitle) + ' ' + encodeURIComponent(strURL);

sns는 LINKES 홈페이지에 열지않고 새로운 창을 띄우기 위해 window.open을 사용하였습니다.
ex> window.open(snsArray[sns]);

또한 각 이미지에 링크를 입력하기 위해 href 링크를 사용하여 이미지 클릭시 링크로 이동하도록 구현하였습니다.
ex> <a href="javascript:toSNS('twitter','공유제목!','http://localhost:3000')" title="트위터로 가져가기"><img src="/images/twitter.png"></a>

메인페이지, 공연상세페이지에 공유기능을 삽입하였습니다.