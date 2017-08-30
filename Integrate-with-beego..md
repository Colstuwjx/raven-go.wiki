Here is an example which explains how to integrate with beego.

> Panic

```
# beego project `main.go`
# reference: https://stackoverflow.com/questions/44961304/use-sentry-with-beego

func recoverPanic(ctx *context.Context) {
	defer func() {
		if err := recover(); err != nil {
			beego.Error("Send error to sentry also panic..")
		}
	}()

	if err := recover(); err != nil {
		if err == beego.ErrAbort {
			beego.Error("Unexpected exception, abort..")
			return
		}

		errStr := fmt.Sprint(err)
		packet := raven.NewPacket(errStr, raven.NewException(errors.New(errStr), raven.NewStacktrace(2, 3, nil)), raven.NewHttp(ctx.Request))

		var additionalCtx = map[string]interface{}{}
		for k, v := range ctx.Input.Params() {
			additionalCtx[k] = v
		}
		additionalCtx["body"] = string(ctx.Input.RequestBody)

		raven.Capture(packet, nil, additionalCtx)
		ctx.ResponseWriter.WriteHeader(http.StatusInternalServerError)

		beego.Error("the request url is ", ctx.Input.URL())
		beego.Error("Handler crashed with error: ", err)

		for i := 1; ; i++ {
			_, file, line, ok := runtime.Caller(i)
			if !ok {
				break
			}
			beego.Error(file, line)
		}
	}
}

func main() {
  ...
  # override the panic handler
  beego.BConfig.RecoverFunc = recoverPanic
  ...
}

// TODO: fatal error, goroutine panics.
```