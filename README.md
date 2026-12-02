# cshell
Description: Building a shell using "Build Your Own X"

Notes:
    Shell is a command line interpreter acting as a middle man between the Kernel and User
    Mac Finder is Graphical Shell
    Basic loop: Read Line -> process line -> execute -> return
    Looking at the fork() function, at first I was confused why we check if it is both a child or a parent. Then I realized that the fork was cloning the process so there was now the child and parent both running those. I wondered why cant we just execute? I found that if not the shell would just be overwritten as it called an executeable duhh. This was interesting to see how processes are forked.
    Overall it was interesting to see how this software work and was interesting to see that its not as complicated as I thought.
