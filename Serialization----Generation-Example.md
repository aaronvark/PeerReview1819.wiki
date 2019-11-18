Below is a small example of asking questions about the code environment (Assembly) you're currently running in. This is then parsed into data that we can use to generate code. The only missing link is UI that edits this data before it generates, and we have a useful system!

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;
using System.Reflection;

public class Reflection
{
    [MenuItem("Tools/Regenerate Enums")]
    static void Start()
    {
        // Executing Assembly is what we're coding inside our project
        Assembly myAssembly = Assembly.GetExecutingAssembly();
        System.Type[] types = myAssembly.GetTypes();

        // List to store enums we find
        List<System.Type> foundEnums = new List<System.Type>();

        foreach( System.Type t in types)
        {
            if (t.IsEnum && t.Namespace == GeneratedCodeGenerator.nspace)
            {
                // Store type
                foundEnums.Add(t);
            }

        }

        // Data we need to send to generation class
        List<string> typeNames = new List<string>();
        List<Dictionary<string, int>> values = new List<Dictionary<string, int>>();

        // For all stored type
        for (int i = 0; i < foundEnums.Count; ++i)
        {
            // Generate list of names
            typeNames.Add(foundEnums[i].Name);

            // Generate dictionary and add to list
            string[] enumNames = foundEnums[i].GetEnumNames();
            int[] enumValues = (int[])foundEnums[i].GetEnumValues();

            // Build Dictionary instance to put in list data
            Dictionary<string, int> tempDict = new Dictionary<string, int>();
            for (int e = 0; e < enumNames.Length; ++e)
            {
                tempDict.Add(enumNames[e], enumValues[e]);
            }

            // Push into data
            values.Add(tempDict);
        }

        // Regenerate the enums we just found, really useful!
        GeneratedCodeGenerator.Generate(typeNames.ToArray(), values.ToArray());
    }
}
```