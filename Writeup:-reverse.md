Решения [задачек по reverse](https://github.com/xairy/mipt-ctf/tree/master/08-reverse).

# Контест по Intel синтаксису

## zero

```
"mov eax, 1\n"
```

## next

```
"dec ax\n"
```

## egalite

```
"cmp ax, bx\n"
"cmovg dx, ax\n"
"cmovle dx, bx\n"
```

## sum

```
"mov rdx, rax\n"
"sub rdx, rbx\n"
```

## lea

```
"lea rdx, [rax + rax * 4]\n"
```

## imul

```
"cqo\n"
"idiv rbx\n"
"mov rdx, rax\n"
```

## f

```
"xor rbx, rbx\n"
"mov bl, al\n"

"mov rdx, 1\n"
"mov rcx, rbx\n"
"loop:\n"
"cmp rcx, 0\n"
"je exit\n"
"imul rdx, rcx\n"
"dec rcx\n"
"jmp loop\n"

"exit:\n"
```

## X

```
"mov rcx, 1\n"
"mov rdx, 1\n"

"loop:\n"
"cmp rax, rdx\n"
"je exit\n"
"inc rcx\n"
"imul rdx, rcx\n"
"jmp loop\n"

"exit:\n"
"mov rbx, rcx\n"
```

## vector

```
"mov rbx, 0\n"
"mov rdx, 0\n"

"loop:\n"
"cmp rdx, rcx\n"
"je exit\n"
"add rbx, [rax + rdx * 8]\n"
"inc rdx\n"
"jmp loop\n"

"exit:\n"
```

## J-1

```
fld1
fdiv DWORD PTR [esp+28]
fstp QWORD PTR [esp+4]
```

## J-2

```
fld DWORD PTR [esp+28]
fldpi
faddp st(1), st(0)
fstp QWORD PTR [esp+4]
```

## J-3

```
fld DWORD PTR [esp+28]
fldln2
fsubp st(1)
fstp QWORD PTR [esp+4]
```