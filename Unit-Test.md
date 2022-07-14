## Test 용어 정리 
- [link](https://smart-factory-lee-joon-ho.tistory.com/76)  
- smoke test : 본격적인 테스트 수행에 앞서 구축된 환경에서 테스트가 가능한지 판단하기 위한 테스트 (빌드테스트)  
- sanity test : 작은 변화들이 코드나 기능상에 이슈를 만들었는지를 확인하기 위한 테스트  
- canary test : 새로 개발한 sw 버전으로 모든 사용자가 한번에 넘어오는 것이 아니라 이전 버전과 혼용해서 사용하는 방식  
## unittest 관련 document 
[unittest official doc](https://docs.python.org/3/library/unittest.html)  
[unittest official korean](https://docs.python.org/ko/3/library/unittest.html)  
[unittest](https://wikidocs.net/16107)  
[unittest blog](https://www.daleseo.com/python-unittest-testcase/)  
[coverage](https://lsjsj92.tistory.com/574)  
[coverage.py](https://coverage.readthedocs.io/en/6.3.2/cmd.html#html-annotation-coverage-html)  
[unittest.mock](https://docs.python.org/ko/3/library/unittest.mock-examples.html)  
[pytest doc](https://docs.pytest.org/en/7.0.x/)  
파이썬 단위 테스트에 대한 개념 블로그 [link](https://www.daleseo.com/python-unittest-testcase/)  
목에 대한 개념 블로그 [link](https://www.daleseo.com/python-unittest-mock/)  
mock 패치에 대한 블로그 [link](https://www.daleseo.com/python-unittest-mock-patch/)

### pip install 
- python -m pip install coverage

### 명령어 
1. 단위테스트  
python -m unittest -v TestCalculator.py  
2. 커버리지  
coverage report  
coverage html  
coverage run --source=src --omit="./test/Test_*" -m unittest discover .\test\Test*.py

### unittest 
- exception(divide by zero) 사용하기 : [stackoverflow](https://stackoverflow.com/questions/37523225/why-doesnt-pythons-unittest-assertraises-raise-an-error-here)

### mock 
<pre><code>from unittest.mock import MagicMock

class testClass():
    def method(parameter_list):
        pass

test_class = testClass()
test_class.method = MagicMock(return_value=10)
test = test_class.method(1, 2, 3, key='value')
print(test)
</code></pre>  