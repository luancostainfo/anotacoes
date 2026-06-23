- Hoje, a melhor forma de utilizar o docker no windows é instalando o WSL2 - Windows Subsystem for Linux

![](img/Pasted%20image%2020241121223342.png)

## Instalação

```bash
wsl --install
```

Para acessar o C:\ do WSL fazemos

```bash
cd /mnt/c
```

Ao utilizar o WSL, ao invés de ficar acessando arquivo que estão no Windows, iremos passar a guardar nossos arquivos em /home/usuario.

Ao usar os diretórios do windows (/mount) serão feitas operações de rede para ler e escrever. Então existe perda de performance.

https://chatgpt.com/c/6741d17f-4f64-8006-b36b-897bead5f165



