> [!WARNING]
> RASCUNHO!! Melhor do que nada.

// https://twhl.info/wiki/page/Half-Life_Programming_-_Debugging

// Config gdb:

// file hl_linux

// set args -dev -console -w 1280 -h 720 -game testmod

// Roda e pega o LD_LIBRARY_PATH

// Meu LD_LIBRARY_PATH:

// LD_LIBRARY_PATH=/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/pinned_libs_32:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/pinned_libs_64:/usr/lib/x86_64-linux-gnu/libfakeroot:/lib/i386-linux-gnu:/usr/local/lib:/lib/x86_64-linux-gnu:/lib32:/libx32:/lib:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib/i386-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib/i386-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib/x86_64-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib/x86_64-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib:/home/victor/.steam/debian-installation/steamapps/common/Half-Life

// Fica assim no vscode:

```json
{
    "configurations": [
    {
        "name": "(gdb) Hu3",
        "type": "cppdbg",
        "request": "launch",
        "program": "/home/victor/Stuff/Hu3-Links/common/Half-Life/hl_linux",
        "args": ["-dev", "-console", "-w", "1280", "-h", "720", "-game", "Hu3-Life"],
        "stopAtEntry": false,
        "cwd": "/home/victor/Stuff/Hu3-Links/common/Half-Life/",
        "environment": [{ "name": "LD_LIBRARY_PATH", "value": "/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/pinned_libs_32:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/pinned_libs_64:/usr/lib/x86_64-linux-gnu/libfakeroot:/lib/i386-linux-gnu:/usr/local/lib:/lib/x86_64-linux-gnu:/lib32:/libx32:/lib:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib/i386-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib/i386-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib/x86_64-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib/x86_64-linux-gnu:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/lib:/home/victor/.steam/debian-installation/ubuntu12_32/steam-runtime/usr/lib:/home/victor/.steam/debian-installation/steamapps/common/Half-Life" }],
        "externalConsole": false,
        "MIMode": "gdb",
        "setupCommands": [
            {
                "description": "Enable pretty-printing for gdb",
                "text": "-enable-pretty-printing",
                "ignoreFailures": true
            },
            {
                "description": "Set Disassembly Flavor to Intel",
                "text": "-gdb-set disassembly-flavor intel",
                "ignoreFailures": true
            }
        ]
    }
    ]
}
```

// Comandos

// make clean

// make && cp release/hl.so /home/victor/Stuff/Hu3-Links/common/Half-Life/Hu3-Life/dlls/ && cp release/client.so /home/victor/Stuff/Hu3-Links/common/Half-Life/Hu3-Life/cl_dlls/

// CFG=debug make clean

// CFG=debug make && cp debug/hl* /home/victor/Stuff/Hu3-Links/common/Half-Life/Hu3-Life/dlls/ && cp debug/client* /home/victor/Stuff/Hu3-Links/common/Half-Life/Hu3-Life/cl_dlls/



steam steam://rungameid/9371473878016065606