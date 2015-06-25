#Working with GIT and GitHub

##Installation

GIT may already be on your computer. If it is not, obtain and install it as follows, depending on your operating system:  

1. **Linux**  
   - RedHat/Fedora/CentOS - `sudo yum install git`  
     You may need to delve into special install options if you are using CentOS. CentOS runs way behind the cutting edge of almost all GNU/Linux tools, and sometimes only very old versions are available. Git is one of these tools and you may find some advanced features are missing (e.g., off the top of my head are `git subtree` and `git gui` which are missing from the standard git install of CentOS 6). 
   - Ubuntu/Debian - `sudo apt-get install git`  

2. **Mac**  
    Download and install from [http://git-scm.com/download/mac](http://git-scm.com/download/mac)  ; or as part of the GitHub for Mac tool, at [http://mac.github.com](http://mac.github.com).  

3. **Windows**    
    Download and install Git For Windows from [http://git-scm.com/download/win](http://git-scm.com/download/win). More information on this version is at [http://msysgit.github.io/](http://msysgit.github.io/). Or install GIT as part of the GitHub for Windows tool, at [http://windows.github.com/](http://windows.github.com/). 

## Configuration

Follow standard install and configuration instructions, e.g., at http://git-scm.com/book/en/v2/Getting-Started-Installing-Git, and http://git-scm.com/book/en/v2/Getting-Started-Git-Basics. Also check out [my git cheat-sheet](https://github.com/duncombe/my_git_cheat-sheet). 

Some things you will need to do right away is to be sure that GIT knows about the proxy server, and to set your user name and email address. 

From the git shell, use these commands to inform Git of your email address and name:

```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

For the proxy, enter these commands:

```
git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
git config --global https.proxy https://proxyuser:proxypwd@proxy.server.com:8080
```

- change `proxyuser` to your proxy user   
- change `proxypwd` to your proxy password   
- leave out `proxyuser:proxypwd@` if you don't have to enter a user and password for your proxy server
- change proxy.server.com to the URL of your proxy server   
- change 8080 to the proxy port configured on your proxy server   

If you decide at any time to reset this proxy and work without (no proxy) use these commands:
```
git config --global --unset http.proxy
git config --global --unset https.proxy
```  
