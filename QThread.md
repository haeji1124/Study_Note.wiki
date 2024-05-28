```python
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
	# 1. 쓰레드 사용을 위해 쓰레드 관련 객체를 만든다
	self.__engine = ThreadEngine()
	self.__thread = Thread() 	
	
	# Construct engine & thread
	self.__engine.moveToThread(self.__thread)
	self.__engine.start()
	self.__thread.start()

	# 시그널이나 함수를 이용하여 Event객체를 Engine에서 동작하도록 한다
	self.getGitInfo()

	def getGitInfo(self):
    	print(Thread.currentThread(), self.getGitInfo.__name__)
        reqEvt = Event(CustomEvent.REPOS_GET, self)                      # 2. Event 클래스에 Event클래스를 상속받은 CustomEvent 클래스를 통해 Event.Code를 추가해준다.
        QCoreApplication.postEvent(self.__engine, reqEvt)              # 3. 엔진을 통해 reqEvt가 실행되도록 큐를 던져준다. 이때 Engine의 customEvent라는 메소드가 실행된다. 함수명은 바뀌면 안된다!! Qt에서 정의된 플로우야
        self.__loading.start()                                         # 4. loading 이미지를 보여준다

	def customEvent(self, evt):                                        # 역시 QCoreApplication.postEvent를 하게되면 엔진으로 받은 객체의 customEvent라는 메소드가 실행된다.
      if evt.code == CustomEvent.REPOS_GET:
            self.onCoreTest(evt)
            
    def onCoreTest(self, evt):
        print(Thread.currentThread(), self.__class__.__name__, self.onCoreTest.__name__)
        print(evt.data) # 여기서 repo list확인 된다
        self.__loading.stop()                                          # 5. 쓰레드가 끝났음으로 loading도 stop한다.

class CustomEvent(Event):
    REPOS_GET = Event.ENGINE_STOP + 1                                  # 객체변수가 아닌 클래스변수를 사용한 이유는 Event 객체마다 Event가 각각 생기는게 아니니까. self.REPOS_GET으로 해버리면 Event객체 생성할때마다 불필요하게 메모리 사용되니 굳이..

class ThreadEngine(Engine):
    def __init__(self):
        super().__init__()
        self.github = getDataFromGithub.GitSync('cae.github.samsungds.net', 'v3', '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', os.path.expanduser(os.path.join('~', '.SFR_manage_system')))
        
    def customEvent(self, evt):                                      # 3.1 customEvent 함수 실행됨
        if evt.code == Event.REPOS_GET:
            self.getRepos(evt)

    def getRepos(self, evt):                                         
        ackEvt = Event(evt.code)                                     # 3.2 ackEvent 객체 생성
        ackEvt << self.github.get_repository_list()                  # 3.3 Event 클래스를 살펴보면 __lshift__ 매직메소드가 존재한다. 이를 통해 self.__data 리스트에 append되도록 코드가 작성되어 있다.
        QCoreApplication.postEvent(evt.caller, ackEvt)               # 3.4 evt.caller 즉 이벤트를 부른 Mainwindow가 엔진이 되고 ackEvt가 처리된다.


# =======================================================================================
# 참고 클래스
# =======================================================================================
class Event(QEvent):
   ENGINE_START = 1000
   ENGINE_STOP  = ENGINE_START + 1

   def __init__(self, code, caller=None):
      super(Event, self).__init__(QEvent.User)

      self.__code   = code
      self.__caller = caller
      self.__data   = []

   def __lshift__(self, other):
      self.__data.append(other)
      return self
```

Edit 버튼을 누르면 현재 파일이 최신인지 확인하고 최신이 아니라면 사용자에게 메세지 박스를 띄우고(최신파일이 아니어서 pull을 진행한다. 니가 edit중인 파일은 .bk로 저장된다.) 메세지박스에서 OK누르면 pull하게 하고 싶었다. 

이때 Edit 버튼을 누르면 thread에 넘기고 거기서 최신인지 확인하고 다시 이벤트를 메인 윈도우로 넘기고 CustomEvent에서 분기처리해서 다시 thread로 넘겨야한다. 







또 메세지박스를 MainWindow 가운데에 놓기 위해서는 self.__msg_box.move(self.mapToGlobal(self.geometry().center()) - self.mapToGlobal(self.__msg_box.geometry().center())) 를 써야한다.

그런데 이 함수의 경우 self.__msg_box.geometry().center()가 필요하다. 이는 msg_box가 한번 show되어야 얻어올 수 있는 값으로 mainwindow에서 처음 msg_box객체를 생성시 show() 한뒤 center로 move하고 hide()하는 코드가 필요하다

```python
class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.__msg_box = QMessageBox(self)
        self.__msg_box.show()
        self.__msg_box.move(self.mapToGlobal(self.geometry().center()) - self.mapToGlobal(self.__msg_box.geometry().center()))
        self.__msg_box.hide()

    def __show_msg_box(self):
        if self.__editBtn.isEnabled():
            self.__msg_box.setWindowTitle("Edit Mode Guide")
            self.__msg_box.setText("If you want to Edit Cell, please click Edit button.")
            self.__msg_box.setIcon(QMessageBox.Information)
            self.__msg_box.setStandardButtons(QMessageBox.Ok)
            self.__msg_box.show()
            self.__msg_box.move(self.mapToGlobal(self.geometry().center()) - self.mapToGlobal(self.__msg_box.geometry().center()))
```