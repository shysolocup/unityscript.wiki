---

### [Home](https://github.com/paishee/unityscript/wiki)

---

<details>

<summary><b> Workspace </b></summary>

> *Main gateway for accessing the API*
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.id) id<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.scenes) scenes<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.objects) objects<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.events) events<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.projectDir) projectDir<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.assetsDir) assetsDir<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.scenesDir) scenesDir<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.scriptsDir) scriptsDir<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.workspaceEvents) workspaceEvents<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.__instances) __instances<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.open()) open()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.on()) on()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.__buildScenes()) __buildScenes()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.__buildScripts()) __buildScripts()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.__formSettings()) __formSettings()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Workspace.__generateID()) __generateID()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> Event </b></summary>

> *Class for the many events*
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Event.name) name<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Event.listeners) listeners<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Event.listen()) listen()<br>
>>> [🛈](https://github.com/paishee/unityscript/wiki/Event.fire()) fire()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> Scene </b></summary>

> *Typing for a Unity Scene*
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Scene.placeholder) placeholder<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Scene.spawn()) spawn()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> GameObject </b></summary>

> *Typing for a GameObject in a Scene*<br>
>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/GameObject.placeholder) placeholder<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/GameObject.placeholder()) placeholder()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> Script </b></summary>

> *Typing for a Unity C# Script* 
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Script.placeholder) placeholder<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Script.placeholder()) placeholder()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> Light </b></summary>

> *Typing for a light source in a Scene*
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Light.placeholder) placeholder<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Light.placeholder()) placeholder()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> Camera </b></summary>

> *Typing for a camera in a Scene*
>>
>> **Properties:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Camera.placeholder) placeholder<br>
>>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/Camera.placeholder()) placeholder()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> EventGroup </b></summary>

> *A list of events*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) but has no extra properties or methods*
> <br>

</details>
<details>

<summary><b> SceneGroup </b></summary>

> *A list of scenes*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/SceneGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> ScriptGroup </b></summary>

> *A list of scripts*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/ScriptGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> SceneChildGroup </b></summary>

> *A list of a scene's children*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/SceneChildGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> SceneGameObjectGroup </b></summary>

> *A list of a scene's game objects*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/SceneGameObjectGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> SceneLightGroup </b></summary>

> *A list of a scene's lights*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/SceneLightGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> SceneCameraGroup </b></summary>

> *A list of a scene's cameras*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) and has no extra properties*
>>
>> **Methods:**
>>> [🛈](https://github.com/paishee/unityscript/wiki/SceneCameraGroup.create()) create()<br>
>>> <br>
>> <br>
> <br>

</details>
<details>

<summary><b> GameObjectGroup </b></summary>

> *A list of every game object across every scene*<br>
> *Extension of a [Soup](https://github.com/paishee/stews/wiki/Soup) but has no extra properties or methods*
> <br>

</details>

<br>