_注意：env与path的写法已经过时_

_注意：main函数已改为传递一个字典作为参数_

***

```python3
from battery.blog.db import Post

class Main:
    def __init__(self, env,path):
        self.env=env
        self.path=path
        self.name ="archive"

    def main(self,request=None,arg=None,plugin=None):
        self.thus = self.env.get_template(self.path+"archive.html")
        return self.thus.render(posts = Post.select())
```

**您需要在__init__函数中定义self.name变量**

**main函数将在访问｀/<self.name>｀时被调用**