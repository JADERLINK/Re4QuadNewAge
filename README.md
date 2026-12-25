# New versions in: [RE4QuadUltimateEditor](https://github.com/JADERLINK/RE4QuadUltimateEditor)

### Conditions for forks

Forks are welcome; however, I ask that you rename your repository to RE4Quad&lt;your_username&gt;. If you intend to release a version to the public, please also change the name of the executable and the program's internal name. You can also use any name, provided you don't use Re4Quad, Re4QuadEditor, RE4QuadUltimateEditor, or Re4QuadExtremeEditor. This is to ensure that the original version can be distinguished from any forks. Thank you for your understanding.

## Re4QuadNewAge

![](https://i.imgur.com/WvuAgHi.png)

**Info:**
<br>License: MIT Licence
<br>Language: C#
<br>Platform: Windows
<br>Dependency: Microsoft .NET Framework 4.8
<br>Requires openGL 3.3 or higher

**Translate from Portuguese Brazil**

O "Re4 Quad Extreme Editor" é um programa voltado para a edição de arquivos do jogo "Resident Evil 4" (RE4). Ele permite a edição de vários arquivos ESL, ETS, ITA e AEV em um editor com visualização de cenário em 3D, compatível tanto com a versão clássica da Ubisoft (2005/2007), com a versão de PS2, quanto com a versão UHD da Steam (2014), e as versões de PS4 e Switch (NS)​. No qual agora conta com a visualização de modelos de cenários customizados/editados.

**Update 1.2.4**
<br>Adicionado suporte parcial para edição do arquivo EFFBLOB (arquivo de Efeitos EFF);

**Update 1.2.3**
<br>Adicionado suporte parcial para edição do arquivo LIT;

**Update 1.2.2**
<br>Implementadas as últimas mudanças do "JADERLINK_MODEL_VIEWER" da V.1.0.6;
<br>Adicionado suporte para carregar modelos e cenários da versão de PS4 e NS do Re4;
<br>Adicionado suporte parcial (adaptado) para os arquivos AEV/ITA da versão de PS4/NS;
<br>Feitos pequenas mudanças/melhorias.

**Update 1.2.1**
<br>Adicionado suporte para os arquivos .DSE e .QuadCustom
<br>Adicionado suporte parcial para os arquivos FSE, EAR, SAR, ESE e EMI.
<br>O arquivo "QuadCustom" é um arquivo próprio do programa, nele você pode ver a posição de objetos dos arquivos que o programa não pode abrir, além de possibilitar visualizar modelos personalizados.

# Re4QuadExtremeEditor.exe

Para abrir o programa, é necessário que sua placa de vídeo (GPU) tenha o OpenGL versão 3.3 ou superior. Caso sua versão seja inferior à requerida, o programa mostrará uma mensagem de erro.

# Para Desenvolvedores:

**Como compilar a partir do código-fonte:**

Requisitos: Visual Studio 2019 ou 2022, com suporte a Csharp;
<br>O projeto conta com três .dlls externas que são baixadas via NuGet, as quais são:
<br> OpenTK, versão: 3.3.3
<br> OpenTK.GLControl, versão: 3.3.3
<br> Newtonsoft.Json, versão: 13.0.3
<br> Aviso: as outras dependências já estão presentes no código-fonte.

# Código de terceiro:

[JADERLINK_MODEL_VIEWER](https://github.com/JADERLINK/JADERLINK_MODEL_VIEWER).
<br>[TGASharpLib by ALEXGREENALEX](https://github.com/ALEXGREENALEX/TGASharpLib).
<br>[DDSReaderSharp by ALEXGREENALEX](https://github.com/ALEXGREENALEX/DDSReaderSharp).
<br>[ScarletLibrary](https://github.com/xdanieldzd/Scarlet)
<br>[OpenTK](https://github.com/opentk/opentk/blob/master/LICENSE.md).
<br>[Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json/blob/master/LICENSE.md).
<br>[Code Project](https://www.codeproject.com/info/cpol10.aspx)

-----
**At.te: JADERLINK**
<br>2024-11-30
