<div align="center">
    <p align="center">
        <a href="https://www.freebsd.org/">
          <img width="30%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/Freebsd_logo.svg" />
        </a>
    </p>

# [FreeBSD](https://wikipedia.org/wiki/FreeBSD) Toolkit
</div>

[![FreeBSD](https://img.shields.io/badge/FreeBSD-AB2B28?style=for-the-badge&logo=freebsd&logoColor=white)]()
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PL9V4Zu3RroiUwctva2Y_V3L-5jzjv030s&si=_uuGUxSOMFOkrE32)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/freebsd/new/)

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefense"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
timeline
    title FreeBSD Operating System Timeline (1993-2026)

    1993 : FreeBSD Project founded
         : Originated from the 386BSD Patchkit
         : Jordan Hubbard, Nate Williams and Rod Grimes
         : FreeBSD 1.0 released
         : Based on BSD Net/2 and 386BSD

    1994 : FreeBSD 1.1
         : Improved stability and hardware support
         : FreeBSD 2.0 released
         : Transition to 4.4BSD-Lite codebase

    1995 : FreeBSD 2.1
         : Improved networking and system stability
         : Growing Internet server adoption

    1996 : FreeBSD 2.2 development
         : Improved hardware support
         : Continued TCP/IP networking enhancements

    1998 : FreeBSD 3.0
         : Expanded symmetric multiprocessing support
         : ELF executable format
         : Improved architecture portability

    2000 : FreeBSD 4.0
         : Improved networking performance
         : Enhanced SMP capabilities
         : Widely adopted server platform

    2003 : FreeBSD 5.0
         : New threading infrastructure
         : UFS2 filesystem
         : GEOM storage framework
         : Improved SMP architecture

    2005 : FreeBSD 6.0
         : Improved multiprocessor scalability
         : Enhanced networking performance
         : Better hardware and storage support

    2008 : FreeBSD 7.0
         : ULE scheduler improvements
         : ZFS available
         : Improved multicore performance
         : DTrace support

    2009 : FreeBSD 8.0
         : Improved virtualization support
         : VIMAGE network-stack virtualization
         : Enhanced wireless networking

    2012 : FreeBSD 9.0
         : New BSD installer
         : Improved ZFS integration
         : Capsicum capability-based security
         : Enhanced networking

    2014 : FreeBSD 10.0
         : Clang becomes default compiler on major platforms
         : BHyVe virtualization improvements
         : pkg package-management modernization
         : Improved ARM support

    2016 : FreeBSD 11.0
         : Improved virtualization and networking
         : Enhanced wireless support
         : Better hardware compatibility

    2018 : FreeBSD 12.0
         : Improved graphics and networking
         : Enhanced virtual-memory management
         : Better multicore scalability

    2021 : FreeBSD 13.0
         : LLVM toolchain updates
         : Improved OpenZFS integration
         : Better ARM64 support
         : Enhanced networking and security

    2023 : FreeBSD 14.0
         : Updated LLVM toolchain
         : Improved OpenZFS support
         : Modernized networking and hardware support

    2024 : FreeBSD 14.1 and 14.2
         : Maintenance and security updates
         : Improved hardware compatibility
         : Continued performance refinements

    2025 : FreeBSD 15.0
         : pkgbase technology preview
         : Native inotify implementation
         : Rootless release-image generation
         : OpenZFS and cryptographic library updates

    2026 : FreeBSD 15.1 and 15.2
         : Continued FreeBSD 15 development
         : Security and maintenance improvements
         : Modern package and system-management ecosystem
```

## 📖 Contents
- [My Awesome Lists](#my-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)



```bsd
sudo pkg update
sudo pkg upgrade
```

## Install SSH server

```bsd
sudo pkg install openssh-portable
sudo sysrc sshd_enable=YES
sudo service sshd start
```

## Install Tools

- Development Tools
    ```bsd
    sudo pkg install python git curl wget gcc llvm cmake tmux
    ```

- Virtualization Tools
    ```bsd
    sudo pkg install qemu
    ```

- Browser
    ```bsd
    sudo pkg install firefox chromium tor-browser
    ```
- IDE
    ```bsd
    sudo pkg install geany vscode
    ```
- Multimedia
    ```bsd
    sudo pkg install vlc
    ```

##

### My Awesome Lists
You can access the my awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/FreeBSD-Toolkit/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#freebsd-toolkit)
