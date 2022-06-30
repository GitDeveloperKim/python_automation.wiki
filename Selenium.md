## 환경 세팅 
- 크롬 설정에서 크롬 버전 확인 104.xxxxxx
- 해당 버전의 크롬 드라이버 다운  
- [link](https://chromedriver.chromium.org/downloads)

## 사용법 
- [사용법](https://pythondocs.net/selenium/%EC%85%80%EB%A0%88%EB%8B%88%EC%9B%80-%ED%81%AC%EB%A1%A4%EB%9F%AC-%EA%B8%B0%EB%B3%B8-%EC%82%AC%EC%9A%A9%EB%B2%95/)
- 로그인 하기 
<pre><code> from selenium import webdriver

QTEST_URL = "http://16.3.55.172/portal/loginform"
driver = webdriver.Chrome("./driver/chromedriver.exe")
url = QTEST_URL
driver.get(url)

driver.implicitly_wait(3)
driver.find_element_by_id("userName").send_keys("id 입력")
driver.find_element_by_id("password").send_keys("pwd 입력")
driver.find_element_by_id("loginButton").click()
driver.implicitly_wait(3)
driver.get_screenshot_as_file("login_capture.png")
</code></pre>

