# Лабораторные работы по Операционным Системам
## Лабораторная 1 (модульная программа по вычислению факториала на C++):
### 1) Заголовочный файл c функцией:
``` cpp 
  long long factorial(long long);
```
### Сама функция:
``` cpp 
  #include "factorial.h"
  long long factorial(long long n){
	long long s=1;
	for(long long i=1;i<=n;i++) s*=i;
	return s;
  }
```
### Вызов функции:
``` cpp 
  #include <iostream>
  #include "factorial.h"
  
  using namespace std;
  
  int main (){     
  	cout<<factorial(12);
  	return 0;
  }
```
<img width="955" height="111" alt="image" src="https://github.com/user-attachments/assets/bc50cf06-130f-4fc6-a8b4-a8f9d396d0d7" />

### Оптимизация 0 уровня:
```asm
	.file	"factorial.cpp"
	.text
	.globl	_Z9factorialx
	.def	_Z9factorialx;	.scl	2;	.type	32;	.endef
	.seh_proc	_Z9factorialx
_Z9factorialx:           ;long long factorial(long long n)
.LFB0:                   ;Метка на начало функции
	pushq	%rbp             ;Сохранение старого укателя кадра стека
	.seh_pushreg	%rbp     
	movq	%rsp, %rbp       ;Установка нового указателя кадра стека
	.seh_setframe	%rbp, 0  
	subq	$16, %rsp        ;Выделение 16 байт на стеке для переменных 
	.seh_stackalloc	16       
	.seh_endprologue         
	movq	%rcx, 16(%rbp)   ;Аргумент n сохраняется на стеке
	movq	$1, -8(%rbp)     ;result = 1
	movq	$1, -16(%rbp)    ;i = 1
.L3:                     ;Начало цикла
	movq	-16(%rbp), %rax  ;Загрузить i в rax
	cmpq	16(%rbp), %rax   ;Сравнение i и n
	jg	.L2                ;Если i>n, то выход из цикла и перейти на .L2
	movq	-8(%rbp), %rax   ;rax = result
	imulq	-16(%rbp), %rax  ;rax = result*i
	movq	%rax, -8(%rbp)   ;result = rax
	addq	$1, -16(%rbp)    ;i++
	jmp	.L3                ;Переходит на проверку условия
.L2:                     ;Выход из цикла
	movq	-8(%rbp), %rax   ;rax = result
	addq	$16, %rsp        ;Восстановить стек, доступ к перезаписи
	popq	%rbp             ;Восстановить старый укатель кадра стека
	ret                    ;Возврат в вызывающую функцию
	.seh_endproc             
	.ident	"GCC: (x86_64-posix-seh-rev0, Built by MinGW-W64 project) 8.1.0"
```

### Оптимизация 3 уровня:
```asm
	.file	"factorial.cpp"
	.text
	.p2align 4,,15
	.globl	_Z9factorialx
	.def	_Z9factorialx;	.scl	2;	.type	32;	.endef
	.seh_proc	_Z9factorialx
_Z9factorialx:
.LFB0:
	.seh_endprologue
	testq	%rcx, %rcx
	jle	.L7
	leaq	-1(%rcx), %rax
	cmpq	$4, %rax
	jbe	.L8
	movq	%rcx, %rdx
	movdqa	.LC0(%rip), %xmm1
	xorl	%eax, %eax
	movdqa	.LC1(%rip), %xmm2
	shrq	%rdx
	movdqa	.LC2(%rip), %xmm5
	.p2align 4,,10
.L5:
	movdqa	%xmm2, %xmm0
	movdqa	%xmm1, %xmm3
	movdqa	%xmm2, %xmm4
	psrlq	$32, %xmm0
	addq	$1, %rax
	psrlq	$32, %xmm3
	cmpq	%rdx, %rax
	pmuludq	%xmm1, %xmm0
	pmuludq	%xmm3, %xmm2
	pmuludq	%xmm1, %xmm4
	paddq	%xmm5, %xmm1
	paddq	%xmm2, %xmm0
	psllq	$32, %xmm0
	movdqa	%xmm4, %xmm2
	paddq	%xmm0, %xmm2
	jne	.L5
	movdqa	%xmm2, %xmm4
	movdqa	%xmm2, %xmm1
	movdqa	%xmm2, %xmm0
	psrldq	$8, %xmm4
	movq	%rcx, %r8
	movdqa	%xmm4, %xmm3
	psrlq	$32, %xmm1
	andq	$-2, %r8
	psrlq	$32, %xmm3
	leaq	1(%r8), %rdx
	cmpq	%r8, %rcx
	pmuludq	%xmm4, %xmm1
	pmuludq	%xmm3, %xmm2
	pmuludq	%xmm4, %xmm0
	paddq	%xmm2, %xmm1
	psllq	$32, %xmm1
	paddq	%xmm1, %xmm0
	movq	%xmm0, %rax
	je	.L1
.L3:
	leaq	1(%rdx), %r8
	imulq	%rdx, %rax
	cmpq	%r8, %rcx
	jl	.L1
	imulq	%r8, %rax
	leaq	2(%rdx), %r8
	cmpq	%r8, %rcx
	jl	.L1
	imulq	%r8, %rax
	leaq	3(%rdx), %r8
	cmpq	%r8, %rcx
	jl	.L1
	imulq	%r8, %rax
	addq	$4, %rdx
	cmpq	%rdx, %rcx
	jl	.L1
	imulq	%rdx, %rax
.L1:
	ret
	.p2align 4,,10
.L7:
	movl	$1, %eax
	ret
.L8:
	movl	$1, %edx
	movl	$1, %eax
	jmp	.L3
	.seh_endproc
	.section .rdata,"dr"
	.align 16
.LC0:
	.quad	1
	.quad	2
	.align 16
.LC1:
	.quad	1
	.quad	1
	.align 16
.LC2:
	.quad	2
	.quad	2
	.ident	"GCC: (x86_64-posix-seh-rev0, Built by MinGW-W64 project) 8.1.0"
```
### Разработка makefile
```makefile
CXX = g++
CXXFLAGS = -Wall

all: 1.exe
1.exe: 1.o factorial.o 
	$(CXX) 1.o factorial.o -o 1.exe

1.o: 1.cpp factorial.h
	$(CXX) $(CXXFLAGS) -c 1.cpp

factorial.o: factorial.cpp factorial.h
	$(CXX) $(CXXFLAGS) -c factorial.cpp

asm:
	$(CXX) factorial.cpp -O0 -S -o 0factorial.asm
	$(CXX) factorial.cpp -O3 -S -o 3factorial.asm
clean:
	del *.o 1.exe *.asm
run: 1.exe
	1.exe 
```
<img width="715" height="693" alt="image" src="https://github.com/user-attachments/assets/44df0874-60c1-40da-9e66-5ebaa6755cb7" />

### 2) Усовершенствованная программа с параллельным процессом и синхронизацией доступа к общему ресурсу в виде файла: 
``` cpp 
#include <iostream>
#include <fstream>
#include <thread>
#include "factorial.h"

using namespace std;

void putit(int a){
	long long fact = factorial(a);
	ofstream in("fact.txt");
	in<<fact;
	in.close();
}

int main(){
	thread out(putit,12);
	out.join();
	long long q;
	ifstream in("fact.txt");
	in>>q;
	in.close();
	cout<<q;
	return 0;
}
```
### Обновленние makefile: 
```makefile
CXX = g++
CXXFLAGS = -Wall

all: 1.exe
1.exe: 1.o factorial.o 
	$(CXX) 1.o factorial.o -o 1.exe

1.o: 1.cpp factorial.h
	$(CXX) $(CXXFLAGS) -c 1.cpp

factorial.o: factorial.cpp factorial.h
	$(CXX) $(CXXFLAGS) -c factorial.cpp

asm:
	$(CXX) factorial.cpp -O0 -S -o 0factorial.asm
	$(CXX) factorial.cpp -O3 -S -o 3factorial.asm
clean:
	del *.o 1.exe *.asm fact.txt
run: 1.exe
	1.exe 
```
<img width="622" height="234" alt="image" src="https://github.com/user-attachments/assets/ec7c04a2-1c5f-40a3-b2b2-5410b8326bce" />

## Лабораторная 2:
### [Видео по созданию виртуальной машины и установки arch linux в oracle virtualbox:](arch_linux.mp4)

## Лабораторная 3a:
### Вариант 1 - Скопировать из все изображения в папку резервного хранения.<br>
### Создание папок, из которой будем копировать и в которую будем копировать, и программы-скрипта на языке bash через nano:
<img width="322" height="50" alt="image" src="https://github.com/user-attachments/assets/a31dd86c-59ad-4bb6-92c5-fdc9e5ae4655" /> <br>

<img width="520" height="220" alt="image" src="https://github.com/user-attachments/assets/a0c8fe72-7e92-4f6d-a127-62851ac6dc22" /> <br>
### Создание картинок для копирования и лишнего txt файла. Запуск скрипта и проверка копирования:
<img width="444" height="194" alt="image" src="https://github.com/user-attachments/assets/5e45c4fe-3cd6-41a5-adae-c342808671f3" />

## Лабораторная 3b:
### Изменение скрипта под powershell:
<img width="231" height="39" alt="image" src="https://github.com/user-attachments/assets/778f6516-ee09-4dd8-94eb-80817494b186" /><br>

<img width="430" height="172" alt="image" src="https://github.com/user-attachments/assets/aed2e505-beaa-48d0-b201-ac47377739b0" /><br>

<img width="425" height="403" alt="image" src="https://github.com/user-attachments/assets/98eb4470-4f4f-4adc-a913-fb46a7fb14d2" />


