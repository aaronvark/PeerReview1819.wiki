Here is a quick-and-dirty version of the UI system built on top of the more properly split generation & serialization samples. You'll notice that a lot of the code of those systems is spread around in this code, and this is because those other systems are refactors of this first attempt! *This was added primarily as reference for how to approach the UI side of editing the data* (but **please** split it up properly, which I will also do, and then I will update this)

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;
using System.Text;
using System.IO;
using System.Reflection;

public class EnumCreator : EditorWindow
{
    const string NAMESPACE = "GeneratedEnums";

    Dictionary<System.Type, Dictionary<string, int>> nameDict = new Dictionary<System.Type, Dictionary<string, int>>();
    System.Type[] typeArray;
    int enumCount = 0;

    string newEnumName = "NewEnum";

    [MenuItem("Tools/Enum Creator")]
    static void Open()
    {
        EditorWindow.GetWindow<EnumCreator>();
    }

    // OnEnable is called on focus, open, code compile, etc
    //  This allows us to do all sorts of cool stuff
    private void OnEnable()
    {
        // Like get an updated list of enums in the GeneratedEnums namespace
        List<System.Type> types = new List<System.Type>();

        // ExecutingAssembly is basically the one we're building (we're the app thats running)
        Assembly assembly = Assembly.GetExecutingAssembly();
        System.Type[] asTypes = assembly.GetTypes();
        foreach( System.Type t in asTypes )
        {
            if ( t.IsEnum && t.Namespace == NAMESPACE )
            {
                types.Add(t);
            }
        }
        typeArray = types.ToArray();

        // Get enum names for all types we found
        for( int i = 0; i < typeArray.Length; ++i)
        {
            string[] names = typeArray[i].GetEnumNames();
            int[] values = (int[])typeArray[i].GetEnumValues();
            nameDict[typeArray[i]] = new Dictionary<string, int>();

            for( int n = 0; n < names.Length; ++n)
            {
                nameDict[typeArray[i]].Add(names[n], values[n]);
            }
        }
    }

    // Update is called once per frame
    private void OnGUI()
    {
        // If the enums exist
        if (typeArray.Length > 0)
        {
            // For each enum we found
            for (int i = 0; i < typeArray.Length; ++i)
            {
                EditorGUILayout.LabelField(typeArray[i].ToString(), EditorStyles.boldLabel);
                EditorGUI.indentLevel++;
                    ChangeEnum(i);
                EditorGUI.indentLevel--;
            }
        }

        EditorGUILayout.Space();

        EditorGUILayout.BeginHorizontal();
        newEnumName = EditorGUILayout.TextField(newEnumName, GUILayout.MaxWidth(200));
        if (GUILayout.Button("Add", GUILayout.MaxWidth(200)))
        {
            Generate(newEnumName);
        }
        EditorGUILayout.EndHorizontal();

        EditorGUILayout.Space();

        EditorGUILayout.BeginHorizontal();
        EditorGUILayout.Space();
        if (GUILayout.Button("Generate", GUILayout.MaxWidth(200)))
        {
            Generate();
        }
        EditorGUILayout.EndHorizontal();
    }

    void ChangeEnum(int i)
    {
        // Render an editable list (that you can add/remove from)
        Dictionary<string, int> names = nameDict[typeArray[i]];
        foreach (KeyValuePair<string, int> pair in names)
        {
            EditorGUILayout.BeginHorizontal();

            EditorGUI.BeginChangeCheck();
            string newName = EditorGUILayout.TextField(pair.Key, GUILayout.MaxWidth(200));
            if (EditorGUI.EndChangeCheck())
            {
                // Add new pair with current value and changed key
                //TODO: prevent jumping around in the input field
                //TODO: impact on code potentially using these enums must be dealt with
                //  Maybe by forcing GUI focus to our new index?
                //  Or just rethink how this is done... more of a pop-up window?
                names.Add(newName, pair.Value);
                names.Remove(pair.Key);

                // break on changes
                break;
            }

            EditorGUI.BeginChangeCheck();
            int newValue = EditorGUILayout.IntField(pair.Value, GUILayout.MaxWidth(200));
            if (EditorGUI.EndChangeCheck())
            {
                // Add set the value for this pair
                nameDict[typeArray[i]][pair.Key] = newValue;

                // TODO: Write back into code generation, and 
                // AssetDatabase.Refresh

                // break loop on changes
                break;
            }

            EditorGUILayout.EndHorizontal();
        }

        AddEnum(names);
    }

    string addName = "NAME";
    int addValue = 0;
    void AddEnum(Dictionary<string, int> names) 
    {
        EditorGUILayout.BeginHorizontal();

        GUI.backgroundColor = Color.green;

        addName = EditorGUILayout.TextField(addName, GUILayout.MaxWidth(200));
        addValue = EditorGUILayout.IntField(addValue, GUILayout.MaxWidth(200));

        if ( GUILayout.Button( "Add", GUILayout.MaxWidth(100)) )
        {
            if ( !names.ContainsKey(addName ) ) 
            {
                names.Add(addName, addValue);
            }
        }

        GUI.backgroundColor = Color.white;

        EditorGUILayout.EndHorizontal();
    }

    // Do the whole code generation thing
    void Generate( params string[] toAdd )
    {
        // So we can append easily
        StringBuilder sb = new StringBuilder();
        Header(sb);

        // for each Type we have write the end
        for (int i = 0; i < typeArray.Length; ++i)
        {
            string[] enumSplit = typeArray[i].ToString().Split('.'); //t('.');
            string enumShortName = enumSplit[enumSplit.Length - 1];
            Enum(sb, enumShortName, nameDict[typeArray[i]]);
        }

        for( int i = 0; i < toAdd.Length; ++i)
        {
            Enum(sb, toAdd[i], null);
        }

        Footer(sb);

        // And write to a file
        StreamWriter sw = new StreamWriter(Path.Combine(Application.dataPath, "Editor/Test.cs"));
        sw.Write(sb);
        sw.Flush();
        sw.Close();

        AssetDatabase.Refresh();
    }

    void Header( StringBuilder sb )
    {
        sb.AppendLine($"namespace {NAMESPACE}\n{{");
    }

    void Enum(StringBuilder sb, string shortName, Dictionary<string,int> pairs )
    {
        //title
        sb.AppendLine($"\tpublic enum {shortName}{{");

        if (pairs != null)
        {
            foreach (KeyValuePair<string, int> pair in pairs)
            {
                sb.AppendLine($"\t\t{pair.Key} = {pair.Value.ToString()},");
            }
        }

        sb.AppendLine("\t}");
    }

    void Footer( StringBuilder sb )
    {
        sb.AppendLine("}");
    }
}
```