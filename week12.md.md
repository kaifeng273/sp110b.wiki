## server
server.c
```
socket -> bind -> listen -> accept -> send/recv -> close
```
```
#include <sys/socket.h>
#include <sys/types.h>
#include <netinet/in.h>
#include <netdb.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <arpa/inet.h>
#include <time.h>
#include <assert.h>
#include <sys/wait.h>

#define PORT 8080
// 通常會把上面這些都丟到 .h檔案裏面

int main(int argc, char *argv[]) {
  // 創建socket object，可以讀取這個物件拿到client資料
  int listenfd = socket(AF_INET, SOCK_STREAM, 0); 
  assert(listenfd >= 0);
  
  // 創建結構
  struct sockaddr_in serv_addr;
  memset(&serv_addr, 0, sizeof(serv_addr));
  serv_addr.sin_family = AF_INET;  // 使用IPv4
  serv_addr.sin_addr.s_addr = htonl(INADDR_ANY);
  serv_addr.sin_port = htons(PORT);  // htonl代表轉成bit

  // bind 綁定地址
  assert(bind(listenfd, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) >= 0);
  // listen 設置監聽，最多十個同時連線
  assert(listen(listenfd, 10) >= 0);
  
  // 設置文字置放區域
  char sendBuff[1025];
  memset(sendBuff, 0, sizeof(sendBuff));
    
  // send/recv
  while(1) {
    // blocking的函數，一定要有人連進來才會讀取下一行
    int connfd = accept(listenfd, (struct sockaddr*)NULL, NULL); // recv
    assert(connfd >= 0);
    // 取得時間(1970年開始到現在的秒數)，並用ctime把tick變成有形式的樣子，
    time_t ticks = time(NULL);
    snprintf(sendBuff, sizeof(sendBuff), "%.24s\r\n", ctime(&ticks));   
    assert(write(connfd, sendBuff, strlen(sendBuff)) >=0);  // send
    close(connfd);
    sleep(1);
  }
}
```
## client
```
socket -> connet -> send/recv -> close
```
client.c
```
#include <sys/socket.h>
#include <sys/types.h>
#include <netinet/in.h>
#include <netdb.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <arpa/inet.h>
#include <time.h>
#include <assert.h>
#include <sys/wait.h>

#define PORT 8080

int main(int argc, char *argv[]) {
  struct sockaddr_in serv_addr;
  memset(&serv_addr, 0, sizeof(serv_addr));  // 把特定區域的值初始化
  serv_addr.sin_family = AF_INET;
  serv_addr.sin_port = htons(PORT);
  assert(inet_pton(AF_INET, "127.0.0.1", &serv_addr.sin_addr) > 0);

  // 創建socket object，可以讀取這個物件拿到server資料
  int sockfd = socket(AF_INET, SOCK_STREAM, 0);
  assert(sockfd >=0);
  
  // connet: 連線到 server
  assert(connect(sockfd, (struct sockaddr *)&serv_addr, sizeof(serv_addr)) >= 0);
  char recvBuff[1024];
  int n;
  while ((n = read(sockfd, recvBuff, sizeof(recvBuff)-1)) > 0) {  // recv
    recvBuff[n] = 0;
    fputs(recvBuff, stdout);  // send
  }
  return 0;
}
```
## connetion

net.c
```

#include "net.h"

char ip[SMAX];

char *host_to_ip(char *hostname, char *ip) { // 查出 host 對應的 ip
	struct hostent *host = gethostbyname(hostname);
	/*
	char **pp;
	printf("hostname=%s\n", host->h_name);
	for (pp=host->h_aliases; *pp != NULL; pp++)
		printf("  alias:%s\n", *pp);
	for (pp=host->h_addr_list; *pp != NULL; pp++)
		printf("  address:%s\n", inet_ntop(host->h_addrtype, *pp, ip, SMAX));
	printf("  ip=%s\n", ip);
	*/
	inet_ntop(host->h_addrtype, host->h_addr_list[0], ip, SMAX); // 取第一個 IP
	return ip;
}
/* // 這個在"net.h"有定義
typedef struct net_t{
...
} net_t; // 這樣可以直接呼叫net_t，不用寫 struct net_t
*/
int net_init(net_t *net, int protocol, int side, int port, char *host) {
	memset(net, 0, sizeof(net_t));
	net->protocol = protocol; // net是struct
    //(*net).protocal = protocal;
	net->side = side;
	net->port = port;
	net->serv_ip = (side==CLIENT) ? host_to_ip(host, ip) : "127.0.0.1";
	int socketType = (protocol == TCP) ? SOCK_STREAM : SOCK_DGRAM;
	net->sock_fd = socket(AF_INET, socketType, 0);
  assert(net->sock_fd >= 0);
	net->serv_addr.sin_family = AF_INET;
	net->serv_addr.sin_addr.s_addr = (side == SERVER) ? htonl(INADDR_ANY) : inet_addr(net->serv_ip);
	net->serv_addr.sin_port = htons(net->port);
  return 0;
}

int net_connect(net_t *net) {
	int r = connect(net->sock_fd, (struct sockaddr *)&net->serv_addr, sizeof(net->serv_addr));
	// assert(r>=0);
	return r;
}

int net_bind(net_t *net) {
	int r = bind(net->sock_fd, (struct sockaddr*)&net->serv_addr, sizeof(net->serv_addr));
	assert(r>=0);
	return r;
}

int net_listen(net_t *net) {
	int r = listen(net->sock_fd, 10); // 最多十個同時連線
	assert(r>=0);
	return r;
}

int net_accept(net_t *net) {
	int r = accept(net->sock_fd, (struct sockaddr*)NULL, NULL);
	assert(r>=0);
	return r;
}

int net_close(net_t *net) {
	shutdown(net->sock_fd, SHUT_WR);
	close(net->sock_fd);
	return 0;
}
```