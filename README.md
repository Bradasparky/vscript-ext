# VScript

A SourceMod extension that bridges **SourcePawn** and **VScript**, giving plugins full access to the scripting VM.

This extension is compiled against [Mapbase 2025](https://github.com/mapbase-source/source-sdk-2013/tree/mapbase-mp-2025) headers and requires no gamedata.

Supported Mods:

* Team Fortress 2 Classified

The extension runs on both Linux and Windows, and only supports 64-bit servers.

## Examples

All examples assume you have included [`vscript.inc`](/include/vscript.inc).

### Running VScript Code

> [!IMPORTANT]
> `VScript_Run` requires the VM to be initialized.
> Use `VScript_OnVMInitialized` for code that should run at map start, and `VScript_IsVMInitialized` to guard runtime calls.

```sourcepawn
public void VScript_OnVMInitialized()
{
	VScript_Run("printl(\"Hello from SourcePawn!\")");
}
```

### Calling a VScript Function

Create a reusable call handle once, then call it as many times as needed.
The function is looked up lazily and re-resolved automatically after each map change.

Given a Squirrel function:

```squirrel
function AddNumbers(a, b) { return a + b }
```

```sourcepawn
ScriptCall g_AddNumbers;

public void OnPluginStart()
{
	// int AddNumbers(int a, int b)
	g_AddNumbers = new ScriptCall("AddNumbers", ScriptField_Int, ScriptField_Int, ScriptField_Int);

	RegConsoleCmd("sm_add", Command_Add);
}

Action Command_Add(int client, int args)
{
	g_AddNumbers.Execute(10, 25);
	ReplyToCommand(client, "Result: %d", g_AddNumbers.GetReturnInt());
	return Plugin_Handled;
}
```

### Calling a Function on an Entity Instance

`Execute` runs a function in the root (global) scope. To call a method that belongs to a specific entity use `ExecuteInScope`, passing the entity handle from `VScript_EntityToHScript`.
The same `ScriptCall` handle can be reused across any number of entities. The function is re-resolved for each one automatically.

Given an entity method (e.g. `CTFPlayer::ForceChangeTeam`):

```sourcepawn
ScriptCall g_ForceChangeTeam;

public void OnPluginStart()
{
	// void CTFPlayer::ForceChangeTeam(int team, bool full_team_switch)
	g_ForceChangeTeam = new ScriptCall("ForceChangeTeam", ScriptField_Void, ScriptField_Int, ScriptField_Bool);
}

void ForceChangeClientTeam(int client, int team)
{
	ScriptHandle player = VScript_EntityToHScript(client);
	if (!player)
		return;

	g_ForceChangeTeam.ExecuteInScope(player, team, false);
}
```

### Exposing SourcePawn Functions to VScript

Register functions that VScript code can call.
Registrations persist across map changes:

```sourcepawn
public void OnPluginStart()
{
	// void PrintCenterTextAll(string message)
	VScript_RegisterFunction("PrintCenterTextAll", OnPrintCenterTextAll,
		"Prints a message to all clients in the center of the screen.",
		ScriptField_Void, ScriptField_String);

	// string GetCommandLine()
	VScript_RegisterFunction("GetCommandLine", OnGetCommandLine,
		"Gets the full command line the server was launched with.",
		ScriptField_String);
}

void OnPrintCenterTextAll(ScriptContext context)
{
	char message[256];
	context.GetArgString(0, message, sizeof(message));
	PrintCenterTextAll(message);
}

void OnGetCommandLine(ScriptContext context)
{
	char commandLine[512];
	if (GetCommandLine(commandLine, sizeof(commandLine)))
		context.SetReturnString(commandLine);
	else
		context.RaiseException("GetCommandLine failed!");
}
```

VScript can then call these directly:

```squirrel
PrintCenterTextAll("Hello world!")
printl("This server was launched with:\n" + GetCommandLine())
```

### Accepting Any Type with Variant

Use `ScriptField_Variant` for parameters that accept any type, and `GetArgType` to branch at runtime:

```sourcepawn
public void OnPluginStart()
{
	// void ConPrint(any value)
	VScript_RegisterFunction("ConPrint", OnConPrint,
		"Prints any value to the server console.",
		ScriptField_Void, ScriptField_Variant);
}

void OnConPrint(ScriptContext context)
{
	switch (context.GetArgType(0))
	{
		case ScriptField_Int:
			PrintToServer("%d", context.GetArgInt(0));
		case ScriptField_Float:
			PrintToServer("%f", context.GetArgFloat(0));
		case ScriptField_Bool:
			PrintToServer(context.GetArgBool(0) ? "true" : "false");
		case ScriptField_Void:
			PrintToServer("null");
		case ScriptField_String:
		{
			char buffer[256];
			context.GetArgString(0, buffer, sizeof(buffer));
			PrintToServer(buffer);
		}
	}
}
```

```squirrel
ConPrint("Hello")    // prints: Hello
ConPrint(42)         // prints: 42
ConPrint(3.14)       // prints: 3.14
ConPrint(true)       // prints: true
ConPrint(null)       // prints: null
```

### Adding Methods to Entity Classes

Register methods on VScript classes that all instances of that class inherit:

```sourcepawn
public void OnPluginStart()
{
	// void CBaseEntity::SetRenderColor(int r, int g, int b, int a)
	VScript_RegisterClassFunction("CBaseEntity", "SetRenderColor", OnSetRenderColor,
		"Sets the entity's render color.",
		ScriptField_Void, ScriptField_Int, ScriptField_Int, ScriptField_Int, ScriptField_Int);

	// bool CBasePlayer::IsSourceTV()
	VScript_RegisterClassFunction("CBasePlayer", "IsSourceTV", OnIsSourceTV,
		"Returns whether the player is the SourceTV bot.",
		ScriptField_Bool);
}

void OnSetRenderColor(ScriptContext context)
{
	int entity = context.Entity;
	if (entity == -1)
		return;

	int r = context.GetArgInt(0);
	int g = context.GetArgInt(1);
	int b = context.GetArgInt(2);
	int a = context.GetArgInt(3);
	SetEntityRenderColor(entity, r, g, b, a);
}

void OnIsSourceTV(ScriptContext context)
{
	int player = context.Entity;
	if (player == -1)
		return;

	context.SetReturnBool(IsClientSourceTV(player));
}
```

Now any entity in a script can use the new methods:

```squirrel
local player = PlayerInstanceFromIndex(1)
player.SetRenderColor(255, 0, 0, 255)
printl("Is this player SourceTV? " + (player.IsSourceTV() ? "Yep!" : "Nope."))
```

### Iterating Tables and Arrays

Use `ScriptIterator` to traverse key-value pairs in tables, scopes, and arrays:

```sourcepawn
void PrintTable(ScriptHandle table)
{
	ScriptIterator iter = table.Iterate();
	while (iter.Next())
	{
		char key[64];
		iter.GetKeyString(key, sizeof(key));

		switch (iter.ValueType)
		{
			case ScriptField_Int:
				PrintToServer("%s = %d", key, iter.GetValueInt());
			case ScriptField_Float:
				PrintToServer("%s = %f", key, iter.GetValueFloat());
			case ScriptField_String:
			{
				char val[256];
				iter.GetValueString(val, sizeof(val));
				PrintToServer("%s = %s", key, val);
			}
		}
	}
	delete iter;
}
```

For arrays, keys are integer indices accessible via `GetKeyInt()`:

```sourcepawn
void SumArray(ScriptHandle arr)
{
	int sum = 0;
	ScriptIterator iter = arr.Iterate();
	while (iter.Next())
	{
		sum += iter.GetValueInt();
	}
	delete iter;

	PrintToServer("Sum: %d", sum);
}
```

### Working with Entity Handles

> [!IMPORTANT]
> Entity handles from `VScript_EntityToHScript` and `VScript_GetEntityScriptScope` are managed by the extension and invalidated automatically when the entity is destroyed or the VM shuts down. **Do not close them.**

Pass an entity handle to a VScript function:

```squirrel
function GetEntityName(entity) { return entity.GetName() }
```

```sourcepawn
ScriptCall g_GetEntityName;

public void OnPluginStart()
{
	// string GetEntityName(handle entity)
	g_GetEntityName = new ScriptCall("GetEntityName", ScriptField_String, ScriptField_HScript);
}

void PrintEntityName(int entity)
{
	ScriptHandle hEntity = VScript_EntityToHScript(entity);
	if (!hEntity)
		return;

	if (g_GetEntityName.Execute(hEntity) != ScriptStatus_Done)
		return;

	char name[64];
	g_GetEntityName.GetReturnString(name, sizeof(name));
	PrintToServer("Entity name: %s", name);
}
```

Convert an HSCRIPT back to an entity index inside a callback:

```sourcepawn
public void OnPluginStart()
{
	// void Ignite(handle entity)
	VScript_RegisterFunction("Ignite", OnIgnite,
		"Ignites an entity on fire.",
		ScriptField_Void, ScriptField_HScript);
}

void OnIgnite(ScriptContext context)
{
	int entity = context.GetArgEntity(0);
	if (entity != -1)
		IgniteEntity(entity, 10.0);
}
```

```squirrel
local player = PlayerInstanceFromIndex(1)
Ignite(player)
```

### Working with Entity Scopes

Read and write variables on an entity's script scope:

```sourcepawn
void ReadScriptScope(int entity)
{
	ScriptHandle scope = VScript_GetEntityScriptScope(entity);
	if (!scope)
		return;

	// Read a value set by a script: self.is_boss <- true
	if (scope.HasKey("is_boss") && scope.GetBool("is_boss"))
	{
		// Write a value that scripts can read later
		scope.SetInt("health", 1000);
	}
}
```

## Building

Requires [AMBuild](https://github.com/alliedmodders/ambuild).

1. Create a folder to target as the sdk-root named `hl2sdks`
```bash
mkdir hl2sdks && cd hl2sdks
```
2. Clone `sourcemod` and `metamod-source`. If you're compiling for `sourcemod` 1.12 (Extension v8) use `--branch 1.12-dev`
```bash
git clone --recursive https://github.com/alliedmodders/sourcemod
git clone --recursive https://github.com/alliedmodders/metamod-source
```
3. Clone the `tf2` and `mapbase-mp-2025` sdks into your `hl2sdk` folder and move files out of `hl2sdk-mapbase2025/src`
```bash
git clone --recursive --branch tf2 https://github.com/alliedmodders/hl2sdk hl2sdk-tf2
git clone --no-checkout --branch mapbase-mp-2025 https://github.com/mapbase-source/source-sdk-2013 hl2sdk-mapbase2025
cd hl2sdk-mapbase2025
git sparse-checkout set src/
git checkout
mv src/* .
cd ..
```
4. Copy required libs from `hl2sdk-tf2` to `hl2sdk-mapbase2025`
```bash
cp hl2sdk-tf2/lib/public/x64/mathlib.lib hl2sdk-mapbase2025/lib/public/x64/
cp hl2sdk-tf2/lib/public/x64/tier1.lib hl2sdk-mapbase2025/lib/public/x64/
cp hl2sdk-tf2/lib/public/linux64/mathlib.a hl2sdk-mapbase2025/lib/public/linux64/
cp hl2sdk-tf2/lib/public/linux64/tier1.a hl2sdk-mapbase2025/lib/public/linux64/
cp hl2sdk-tf2/lib/public/linux64/libtier0_srv.so hl2sdk-mapbase2025/lib/public/linux64/
cp hl2sdk-tf2/lib/public/linux64/libvstdlib_srv.so hl2sdk-mapbase2025/lib/public/linux64/
```
5. Clone vscript-ext into a separate folder and update the submodule in `third_party/hl2sdk-manifests`
```bash
git clone --recursive https://github.com/Bradasparky/vscript-ext
cd vscript-ext
git submodule update --init --recursive
```
6. Configure and build. Set `--sdk-root` to the `hl2sdks` folder you created above
```bash
mkdir build && cd build
python3 ../configure.py \
  --sdk=mapbase2025 \
  --mms-path=/path/to/metamod-source \
  --sm-path=/path/to/sourcemod \
  --sdk-root=/path/to/hl2sdks
ambuild
```

---

Special thanks to [Batfoxkid](https://github.com/Batfoxkid) for thoroughly testing the extension and to [Kenzzer](https://github.com/Kenzzer) for helping with the design.
