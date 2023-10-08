Welcome to the Verification wiki!

```
import traceback
import logging


def hoge():
    print("---------------1)traceback.format_exc()")
    logging.error(traceback.format_exc())
    print("---------------2)traceback.extract_stack()")
    logging.error(traceback.extract_stack())
    print("---------------3)logging.error(stack_info=True)")
    logging.error(stack_info=True)
    # logger.error(traceback.format_exc())

def main():
    hoge()

main()


"""
WSL環境での実行ログ

---------------1)traceback.format_exc()
ERROR:root:NoneType: None

---------------2)traceback.extract_stack()
ERROR:root:[<FrameSummary file /home/hirao/_git/sample_python/aaaa.py, line 17 in <module>>, <FrameSummary file /home/hirao/_git/sample_python/aaaa.py, line 15 in main>, <FrameSummary file /home/hirao/_git/sample_python/aaaa.py, line 9 in hoge>]
---------------3)logging.error(stack_info=True)
Traceback (most recent call last):
  File "/home/hirao/_git/sample_python/aaaa.py", line 17, in <module>
    main()
  File "/home/hirao/_git/sample_python/aaaa.py", line 15, in main
    hoge()
  File "/home/hirao/_git/sample_python/aaaa.py", line 11, in hoge
    logging.error(stack_info=True)
TypeError: error() missing 1 required positional argument: 'msg'
"""
```
