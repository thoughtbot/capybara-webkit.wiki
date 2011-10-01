The following problems generally mean that webkit_server has crashed:

* WebkitNoResponseError
* QCoreApplication::postEvent: Unexpected null receiver
* All tests fail after a given test
* WebkitInvalidResponseError with "Invalid command"

If you encounter one of these errors, please set your driver to to :webkit_debug and attach all output from your test to the issue. Without this output, I almost certainly can't do anything to fix your issue.