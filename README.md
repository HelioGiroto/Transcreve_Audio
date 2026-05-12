# Transcreve_Audio

## TRANSCREVE AUDIO PARA OPENCODE NO LINUX E MAC

*Descrição*: 
Um script em Python que abrirá uma pequena janela para que o usuário consiga gravar sua voz que será transcrita e exportada ao clipboard. Esse script pode ser útil para usar dentro do Opencode em forma de comando.

*Similaridade de função*: 
No Antigravity existe um botão de microfone em que o usuário ao clicá-lo, pode gravar seu prompt que o programa converte para texto todo o seu áudio. Nesse script, é possível realizar o mesmo dentro do Opencode ou outras IDE's agênticas. 

*Autor*: 
Helio Giroto

*Data*: 
08/05/2026


## Instalação:

- Biblioteca necessária no Linux:
`sudo apt install ffmpeg`


- Módulos do Python necessários: 
```
 whisper (pip3 install openai-whisper)
 tkinter
 subprocess
 tempfile
 os
 wave
 threading
 numpy
```


- Copie o script em Python para a pasta `bin`:
```bash
cp transcreve_audio.py /bin/
cd /bin
sudo chmod +x transcreve_audio.py
cd 
```


- Teste o script, digitando no Terminal: 
`transcreve_audio.py` 


## Uso do programa: 

1. Clique em "GRAVAR" 

![](transcreve_audio_1.png)

2. Comece a falar seu prompt ou texto

3. Clique em "STOP" ao terminar

![](transcreve_audio_2.png)

4. Aguarde processar

![](transcreve_audio_3.png)

5. Ao aparecer a mensagem "Copiado para o clipboard", vá até onde quer colar o texto transcrito e pressione **"Ctrl + V"** ou **"Ctrl + Shift + V"** (no Opencode).

![](transcreve_audio_4.png)



## Configuração para uso no Opencode

- Crie um arquivo chamado, por exemplo: `audio.md`, com o seguinte conteúdo: 

```md
---
description: Executa o transcritor de áudio
agent: build
---
Executa o transcritor de áudio em background (não bloqueia o chat):
!nohup transcreve_audio.py > /dev/null 2>&1 &
```

- Crie (se não tiver) a pasta `commands` e copie o arquivo `audio.md`:

```bash
# cria a pasta (se não exista):
mkdir .config/opencode/commands
# vai até a pasta criada:
cd .config/opencode/commands
# copia o arquivo audio.md para ela:
cp ~/audio.md .
```

- Reinicie o Opencode

- Na área do prompt digite o comando: `/audio` e "ENTER" para abrir o script.



## Configuração para uso como tecla de atalho no Linux:

Para uso do script, se recomenda o comando `nohup` para que execute o script sem necessidade de abertura de janela de terminal. Para isso, basta colar o seguinte comando em configurações personalizadas de teclas de atalho, Polybar, Tint2, Barras de navegação, etc: 

`nohup transcreve_audio.py > /dev/null 2>&1 &`


Disfrute!

