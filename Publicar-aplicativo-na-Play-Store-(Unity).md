# Como publicar um app na Google Play Store  

Antes de iniciar, é necessário ter uma conta Google de desenvolvedor para poder acessar o Google Play Console.

[Clique aqui para ver um passo a passo de como registrar uma conta de desenvolvedor do Google Play](https://support.google.com/googleplay/android-developer/answer/6112435?hl=pt-BR&ref_topic=3450769&sjid=5964308152178289480-SA#zippy=)  

## Criando o app na Google Play Console  

Ao entrar na página inicial do [Play Console](https://play.google.com/console), clique em Create App.  

![criarApp](https://github.com/LDTTFURB/site_privado/assets/126025055/b559a599-891d-4110-b133-a3b9269222c7)  

Após ter clicado, você será redirecionado para uma página em que são necessárias algumas informações do seu aplicativo.  

![appDetails](https://github.com/LDTTFURB/site_privado/assets/126025055/7320bc0c-33fb-4db7-b1e7-82d0aea676e0)  

Depois disso, aceite os termos de declaração e vá para a próxima página. Assim, você terá pronto um rascunho do seu app. Para continuar, deve-se informar mais alguns detalhes sobre o seu aplicativo:  

![setUpYourApp](https://github.com/LDTTFURB/site_privado/assets/126025055/335d5be8-8a29-4c43-9d9d-cf55ae55a800)  

Caso tenha alguma dúvida em relação aos tópicos, [clique aqui](../video/PublishYourUnityGameOnGooglePlayStoreGuide_2023_r.mp4) para ver o vídeo que explica detalhadamente  cada um deles **(a partir de 01:34)**.  

## Criando a build do app na Unity  

No projeto do seu app na Unity, clique em **File -> Build Settings**:  

![image1](https://github.com/LDTTFURB/site_privado/assets/126025055/4859ebb6-d9b8-4695-a847-48ef8dac0ecf)  

Mude a plataforma selecionada para Android, e então arraste todas as cenas que serão utilizadas no seu aplicativo para a área Scenes In Build:  

![image2](https://github.com/LDTTFURB/site_privado/assets/126025055/5c09bb35-044c-4738-9954-a29b6b781e8d)  

Depois disso clique em **Player Settings**:  

![image2(2)](https://github.com/LDTTFURB/site_privado/assets/126025055/874f9546-deb2-4c61-ac8d-a5106acdcd15)  

Após ter clicado, vá para a seção Other Settings e procure pela subseção Configuration. Quando estiver nela, faça as seguintes alterações:  

- Mude *Scripting Backend* de **Mono** para **IL2CPP**  
- Marque as checkboxes de **ARM65** e **Enable Armv9 Security Features for Arm64**.  

![image3](https://github.com/LDTTFURB/site_privado/assets/126025055/bf5ca341-58b3-448d-9381-a9844ca88baa)  

Agora mude para a seção de Publishing Settings e clique em **Keystore Manager** para criar uma chave de autenticação, ou se já possuir uma, preencha com o nome e senha.  

![image4](https://github.com/LDTTFURB/site_privado/assets/126025055/5657c08d-a46e-48c9-b4f6-6b965c78ed90)  

![image5](https://github.com/LDTTFURB/site_privado/assets/126025055/0a18f65e-2cce-4ff0-9be9-7ee658929394)  

Após isso volte para o menu de Build Settings e faça estas alterações:  

- Marque a opção **Build App Bundle (Google Play)**  
- Mude *Create symbols.zip* para **Public**  

Agora, por fim, clique em Build.  

![image6](https://github.com/LDTTFURB/site_privado/assets/126025055/82350fb0-3c48-48e4-b4c3-ddb8ca7d2005)  

## Upload para o Google Play Console para teste interno  

Antes de publicar o seu aplicativo para produção, é importante distribuir rapidamente os builds para um pequeno grupo de testadores. Assim sendo, volte ao Play Console e clique na parte de **Internal Testing**.  

Para definir as pessoas que irão analisar seu app, vá na aba Testers e clique em **Create email list** e adicione o email de cada membro do seu grupo selecionado.  

Na parte de How testers join your test, um link para que seus testadores possam baixar o seu aplicativo ficará disponível depois que você dar upload nos arquivos.  

![testers](https://github.com/LDTTFURB/site_privado/assets/126025055/4ec6bdab-3c6b-45cb-add6-4bb51135cf7c)  

Para dar upload dos pacotes de seu app, clique em **Releases**, depois em **Create new release** e arraste o arquivo *.aab* para a seção App Bundles. Em seguida, clique nos 3 pontinhos que estão do lado direito do arquivo que você acabou de dar upload, a seguir em **Upload native debug symbols(.zip)** e agora arraste o arquivo *.zip* para a janela.  

![appBundles](https://github.com/LDTTFURB/site_privado/assets/126025055/08e1100f-8501-46c9-9699-7efe3e5caf35)  

![tresPontinhos](https://github.com/LDTTFURB/site_privado/assets/126025055/c7280665-12de-46dd-9113-7287470095f6)  

Após fazer isso, clique em **Start rollout to Internal Testing** e agora seu aplicativo poderá ser baixado na Play Store pelos seus testadores internos através daquele [link disponível](./publicarAppPlayStore.md#upload-para-o-google-play-console-para-teste-interno) *(imagem 1)* em How testers join your test.  

## Publicando o app na Google Play Store  

Para iniciar a produção do seu app, vá até a seção Production, clique em **Country/Region** e selecione os países em que seu aplicativo será publicado.  

Em seguida, clique em **Releases**, depois em **Create new release** e você será redirecionado para uma [interface semelhante](./publicarAppPlayStore.md#upload-para-o-google-play-console-para-teste-interno) *(imagem 2)* a que foi utilizada no teste interno. Entretanto, como já foi feito o upload dos pacotes do app, clique em **Add from library** e selecione o bundle que será postado.  

Por fim, clique em **Review release** e em **Start rollout to Production**. Agora é necessário esperar a equipe do Google validar o seu aplicativo. Após isso, o app estará imediatamente na Play Store.  
