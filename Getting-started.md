## Requirements

* Any Linux distribution. Windows and macOS are not supported.
    * macOS might work.
    * Windows might work under WSL.

## Setting up the server

If you do not want to execute commands from better-console, you can skip this section.

If you want to be able to execute commands, the server must receive input from the named pipe `console`. To do this, put this in your startup script:

```bash
if ! [ -e console ]; then
    mkfifo -m 600 console
fi

exec java -jar server.jar nogui <> console
```

Restart the server, and you should be able to execute server commands by writing to the `console` file:

```bash
echo 'say Hello!' > console
```

## Running better-console

To run better-console, simply `cd` to the server's root directory, and run `better-console`.