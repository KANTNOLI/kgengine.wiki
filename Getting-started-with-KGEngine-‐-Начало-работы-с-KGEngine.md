
> Installing the importer for the project (I recommend Vite) \
> Установка сборщика для проекта (советую Vite)
``` console
npm create vite@latest
```
> The engine supports all frameworks and types \
> Движок поддерживает все фреймворки и типы 
``` console
> Your_project_name

> Your_framework_or_vanilla

> TS_or_JS
```
> Installing all dependencies (THREE.js 0.174.0+) and the engine \
> Установка всех зависимостей (THREE.js 0.174.0+) и движка 
``` console
npm i 
npm i kgengine
npm install --save-dev @types/three
```




``` typescript
import { DefaultCameraSettings } from "kgengine/Engine/Cameras/DefaultCameraSettings.js";
import { CreateScene } from "kgengine/Engine/OtherScripts/CreateScene.js";
import { WebGLEngine } from "kgengine/Engine/VisualEngineConfigs/WebGLEngine.js";

const scene = new CreateScene(); 
// The scene is needed to display our models, where we will transfer them to after creation
// Сцена нужна для отображения наших моделей, куда в дальнейшем мы будем их передавать после создания
const camera = DefaultCameraSettings();
// The camera is needed to view the scene, control the user, and everything like that
// Камера нужна для просмотра сцены, управления пользователем и все в этом духе

const renderer = WebGLEngine();
// A visual engine, it is needed to customize the scene rendering, WebGL is needed in 99.9% of cases with a ready-made setup.
// Визуальный движок, он нужен для настройки рендера сцены, WebGL нужен в 99.9% случаев с готовой настройкой

document.body.appendChild(renderer.domElement);
// Adding rendering to the website
// Добавляем рендеринг на сайт

const animate = () => {
// A function that updates every 1/1000 of a second, by default we just update the scene. 
// Функция которая обновляется каждые 1/1000 секунды, по умолчанию просто обновляем сцену 

  renderer.render(scene.scene, camera);
  requestAnimationFrame(animate);
};

animate();
```

> Viewing visually /
> Просмотр наглядно
https://kantnoli.github.io/kgengine_void/