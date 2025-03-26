``` typescript
import Engine from "kgengine/engine";
import Cameras from "kgengine/cameras";
import OtherScripts from "kgengine/otherScripts";
import Action from "kgengine/playerActions";
import Shaders from "kgengine/shaders";
import Lighting from "kgengine/lighting";
import { Snippets } from "kgengine/objects";

// Создаем сцену для размещения CSS и GL
const sceneGL = new OtherScripts.CreateScene();
const sceneCSS = new OtherScripts.CreateScene();
// Удаление фона чтобы не перекрывало
sceneGL.scene.background = null;

Lighting.DirectionalLightCfg(sceneGL.scene);

// Тоже самое, что и со сценами
const rendererGL = Engine.WebGLEngine();
const renderCSS = Engine.CSS3DEngine();
// Положение сцен, чтобы модели перерисовывали HTML
renderCSS.domElement.appendChild(rendererGL.domElement);

rendererGL.localClippingEnabled = true;
rendererGL.setClearColor(0x000000, 0);

// Создание фона для сцены без перерисовки
renderCSS.domElement.style.backgroundColor = "grey";

const camera = Cameras.DefaultCameraSettings({ x: 0, y: 1, z: 5 });
const controls = Action.OrbitControl(rendererGL, camera);

let css3Object1 = Snippets.CreateCSS3(
  sceneGL.scene,
  sceneCSS.scene,
  { x: 0, y: 0, z: 0 },
  {
    height: 720,
    width: 1280,
  }
);

let cumHelper = Shaders.CamerasCuttingHelper(
  css3Object1,
  camera,
  sceneGL.scene
);

// let cumHelper2 = CamerasCuttingHelper(
//   css3Object1,
//   camera,
//   sceneGL.scene,
//   false,
//   1
// );

let model = new OtherScripts.CreateModel(
  "./KGEngine/Models/default.glb",
  {
    posX: 0,
    posY: 2,
    posZ: 0.5,
    scaleHeight: 0.2,
    scaleLength: 0.2,
    scaleWidth: 0.2,
    rotateX: 24,
  },
  {}
);

model.shaderCreate(cumHelper);

model.addToScene(sceneGL.scene);

document.body.appendChild(renderCSS.domElement);

const animate = () => {
  cumHelper = Shaders.UpdateCamCutHelper(
    cumHelper.object,
    css3Object1,
    camera,
    sceneGL.scene,
    true,
    50
  );

  model.shaderUpdate(cumHelper.Coords);

  controls.update();
  rendererGL.render(sceneGL.scene, camera);
  renderCSS.render(sceneCSS.scene, camera);

  requestAnimationFrame(animate);
};

animate();
```
link soon...