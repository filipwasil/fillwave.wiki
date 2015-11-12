## Getting started

    #include <fillwave/Fillwave.h>

    int main(int argc, char* argv[]) {

        /* Create context */
        ...

        /* Create Engine */
        Engine* fillwave = new Engine(argc, argv);

        /* Enter render loop */
        ...

        /* Destroy Engine */
        delete fillwave;

        /* Destroy Context */
        ...

        exit(EXIT_SUCCESS);
    }

## Rendering Loop (GLFW example)

    void ContextGLFW1::render() {
        while (!glfwWindowShouldClose(window)) {
            GLfloat timeSinceLastFrameInSec, now = glfwGetTime();

            timeSinceLastFrameInSec = now - mTimeExpired;
            mTimeExpired = now;
            fillwave->draw(timeSinceLastFrameInSec);

            /* We were writing to back buffer - make it visible */
            glfwSwapBuffers(window);
      
            /* evaluate GLFW input events */
            glfwPollEvents();
        }
    }

## OpenGL(ES) resources
    /* Engine API */

    pShader  storeShaderFragment(const std::string& path);
    pShader  storeShaderVertex(const std::string& path);
    pShader  storeShaderGeometry(const std::string& path);
    pShader  storeShaderTesselationControl(const std::string& path);
    pShader  storeShaderTesselationEvaluation(const std::string& p);
    pShader  storeShaderFragment(const std::string& name, std::string& source);
    pShader  storeShaderVertex(const std::string& name, std::string& source);
    pShader  storeShaderGeometry(const std::string& name, std::string& source);
    pShader  storeShaderTesselationControl(const std::string& name, std::string& source);
    pShader  storeShaderTesselationEvaluation(const std::string& name, std::string& source);
    pProgram storeProgram(const std::string& , std::vector<pShader>);
    pTexture storeTexture (const std::string&, const GLuint&);
    pTexture2DRenderableDynamic 
                       storeTextureDynamic (const std::string& fragmentShaderPath);
    pTexture3D storeTexture3D(const std::string& path,
                          const std::string& path,
                          const std::string& path,
                          const std::string& path,
                          const std::string& path,
                          const std::string& path);
    pLightSpot storeLightSpot(glm::vec3, glm::vec4, pEntity);
    pLightPoint storeLightPoint(glm::vec3, glm::vec4, pEntity);
    pLightDirectional storeLightDirectional(glm::vec4, glm::vec3);
    pText storeText(std::string,std::string,GLfloat,GLfloat,GLfloat);
    pCursor  storeCursor(pProgram, pTexture, GLfloat);

## Scene elements

### Cameras

    /* Camera with perspective projection */
    pCameraPerspective cameraP = pCameraPerspective ( new space::CameraPerspective
                     glm::vec3(0.0,0.0,6.0), /* position */
                     glm::quat(), /* rotation */                
                     glm::vec3(0.0,1.0,0.0), /* head up direction */         
                     glm::radians(90.0), /* field of view angle */        
                     screenWidth/screenHeight, /* screen ratio */
                     0.1, /* projection near plane */
                     1000.0); /* projection far plane */

    /* Camera with ortographic projection */
    gCameraOrthographic cameraO = pCameraOrtographic ( new     space::CameraOrtographic(glm::vec3(0.0,0.0,6.0),
                         glm::quat(), /* rotation */                
                         -10.0f, /* x left culling */
                         10.0f, /* x right culling */
                         10.0f, /* y up culling */
                         -10.0f, /* y down culling */
                         0.1f, /* z near culling  */
                         1000.0f)); /* z far culling */

### Scene
    /* Orthographic scene */
    pSceneOrthographic sceneO = fillwave::buildSceneOrthographic();
    pScene scene = sceneO;
    fillwave->setCurrentScene(scene);

    /* Perspective scene */
    pScenePerspective sceneP = fillwave::buildScenePerspective();
    pScene scene = sceneP;
    fillwave->setCurrentScene(scene);

### Entity
    pEntity entityParent = buildEntity();
    pEntity entityChild = buildEntity();
    entityParent->attach(entityChild);
    scene->attach(entityParent);

### Model

    pModel model = buildModel(fillwave, program, "model.obj");
    pModel model = pModel (new models::Model(fillwave, program, "model.obj"));
    pModel model = buildModel(fillwave,
                          program,
                          sphere,
                          diffuseMap,
                          normalMap,
                          specularMap,
                          material);

    pModel model = pModel(new Model(fillwave,
                          program,
                          sphere,
                          diffuseMap,
                          normalMap,
                          specularMap,
                          material));

    pModel model = buildModel(fillwave,
                      program,
                      "model.obj",
                      "relativePathToDiffuseMap",
                      "relativePathToNormalsMap",
                      "relativePathToSpecularMap");
                      
    pModel model = pModel (new models::Model(fillwave,
                       program,
                       "model.obj",
                       "relativePathToDiffuseMap",
                       "relativePathToNormalsMap",
                       "relativePathToSpecularMap");

    pModel model = buildModel(fillwave,
                      program,
                      "model.obj",
                      diffuseMapTexture,
                      normalMapTexture,
                      specularMapTexture,
                      material);
    pModel model = pModel (new models::Model(fillwave,
                      program,
                      "model.obj",
                      diffuseMapTexture,
                      normalMapTexture,
                      specularMapTexture,
                      material);
## Model builders

    BuilderModelExternalMaps builder1 (fillwave,
                                   modelPath,
                                   pProgram program,
                                   diffusePath,
                                   normalPath,
                                   specularPath);
    pModel m = builder1.build();


    BuilderModelExternalMaps builder2(fillwave);
    pModel m = builder1.setModelPath(modelPath).
                  setProgram(program).
                  setdiffusePath(diffuseMap).
                  setNormalMapPath(normalsMap).
                  setSpecularMapPath(specularMap).
                  setMaterial(material).
                  build();

    BuilderModelManual builder2 (fillwave,
                             modelPath,
                             program,
                             diffuseMap,
                             normalsMap,
                             specularMap,
                             material);
    pModel m = builder2.build();

    BuilderModelManual builder2 (fillwave);
    pModel m = builder2.setModelPath(modelPath).
                  setProgram(program).
                  setDiffuseMapTexture(diffuseMap).
                  setNormalMapTexture(normalsMap).
                  setSpecularMapTexture(specularMap).
                  setMaterial(material).
                  build();

### Model effects
    pEffect fog(new effects::Fog());
    pEffect boost(new effects::BoostColor(10.0));
    pEffect ccw(new effects::ClockwiseDrawEffect());
    pEffect paint(new effects::Painter());
    pEffect textureOnly(new effects::TextureOnly());

    model->addEffect(fog);

### Particles

    pEmiterPoint water = pEmiterPoint (new::particles::EmiterPointCPU(Engine* fillwave,
                                   GLfloat emitingSurfaceRadius,
                                   GLfloat robustness,
                                   GLint howMany,
                                   glm::vec4 color,
                                   glm::vec3 acceleration,
                                   glm::vec3 velocity,
                                   glm::vec3 distance,
                                   pTexture texture,
                                   GLfloat lifetimeInSec,
                                   GLfloat pointSize,
                                   GLboolean dephTest,
                                   GLfloat alphaCutOff));
                                   
    pEmiterPoint sand = pEmiterPoint (new::particles::EmiterPointGPU(Engine* fillwave,
              GLfloat emitingSourceRate,
              GLuint howMany,
              glm::vec4 color,
              glm::vec3 acceleration,
              glm::vec3 startVelocity,
              glm::vec3 robustnessVelocity,
              glm::vec3 startPosition,
              glm::vec3 robustnessPosition,
              GLfloat startSize,
              GLfloat lifetime,
	          pTexture texture,
	          GLenum blendingSource,
	          GLenum blendingDestination,
	          GLboolean dephTest,
	          GLfloat alphaCutOff));

    water->setBlendingFunction (GL_ONE, GL_ONE);
    sand->setBlendingFunction (GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);

### Skybox

    pTexture3D texture=pTexture3D(new Texture3D("textures_right.png",
                                              "textures_left.png",
                                              "textures_ceil.png",
                                              "textures_floor.png",
                                              "textures_front.png",
                                              "textures_back.png"));
    pSkybox skybox = buildSkybox(engine,
                             texture);
    scene->setSkybox(skybox);

### Terrain

    pShader fs = engine->storeShaderFragment("default.frag");
    pShader vs = engine->storeShaderVertex("default.vert");
    pProgram program = buildProgram(fs + vs);
    pTerrain terrain = buildTerrainVoxel(engine,
                                  program,
                                  "textures/test.png",
                                  new terrain::MountainConstructor(),
                                  5);
    scene->attach(terrain);

### Text

    pText text = engine->storeText( "Hello Fillwave",/* content */
                                "FreeMono",/* font to use */
                                -0.95, /*left bottom y start (-1,1)*/    
                                -0.80, /*left bottom x start (-1,1)*/     
                                100.0, /* text size */
                                eTextEffect::none); /* text effect */

## Callbacks

### Base classes
    TimedCallback(GLfloat timeToFinish,
              eEasing easing = eEasing::None);
    TimedScaleCallback(pEntity entity,
                   glm::vec3 normalizedScaleVec,
                   GLfloat lifetime,
                   eEasing easing);
    TimedRotateCallback(pEntity entity,
                    glm::vec3 axis,
                    GLfloat angle,
                    GLfloat lifeTime,
                    Easing easing);
    TimedMoveCallback(pEntity entity,
                  glm::vec3 endPosition,
                  GLfloat lifeTime,
                  eEasing easing);

### Register/Unregister API
    void registerTimeCallback(actions::EngineCallback* c);
    void registerKeyCallback(actions::EngineCallback* c);
    void registerMouseButtonCallback(actions::EngineCallback* c);
    void registerScrollCallback(actions::EngineCallback* c);
    void registerCharCallback(actions::EngineCallback* c);
    void registerCursorEnterCallback(actions::EngineCallback* c);
    void registerCursorPositionCallback(actions::EngineCallback* c);
    void registerCharacterModsCallback(actions::EngineCallback* c);
    void registerTouchScreenCallback(actions::EngineCallback* c);
    void unregisterTimeCallback(actions::EngineCallback* c);
    void unregisterKeyCallback(actions::EngineCallback* c);
    void unregisterMouseButtonCallback(actions::EngineCallback* c);
    void unregisterScrollCallback(actions::EngineCallback* c);
    void unregisterCharCallback(actions::EngineCallback* c);
    void unregisterCursorEnterCallback(actions::EngineCallback* c);
    void unregisterCursorPositionCallback(actions::EngineCallback*c);
    void unregisterCharacterModsCallback(actions::EngineCallback* c);
    void unregisterTouchScreenCallback(actions::EngineCallback* c);

## Inputs

### Input insertion function - general
    void keyboardCallback(int key,
                          int scancode,
                          int action,
                          int mods) {

        /* Create an event data and fill it */
        fillwave::actions::KeyboardEventData data;
        data.action = action;
        data.key = key;
        data.mode = mods;
        data.scanCode = scancode;
   
        /* Create an event */
        fillwave::actions::KeyboardEvent event(data);
   
        /* Insert created event */
        fillwave->insertInputKey(event);
    }

### Input insertion - other functions
    void insertResizeScreen(actions::KeyboardEvent& e);
    void insertInputKey(actions::KeyboardEvent& e);
    void insertInputMouseButton(actions::MouseButtonEvent& e);
    void insertInputScroll(actions::ScrollEvent  & e);
    void insertInputCharacter(actions::CharacterEvent& e);
    void insertInputCharacterMods(actions::CharacterModsEvent& e);
    void insertInputCursorEnter(actions::CursorEnterEvent& e);
    void insertInputCursorPosition(actions::CursorPositionEvent& e);
    void insertInputTouchScreen(actions::TouchEvent& e);

## Other features
### Capture framebuffer

    void captureFramebufferToFile(const std::string& name);
    void captureFramebufferToBuffer(GLubyte* buffer,
                                    GLint* sizeInBytes,
                                    GLuint format,
                                    GLint bytesPerPixel);


