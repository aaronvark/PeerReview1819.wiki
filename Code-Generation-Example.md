This is a small sample of generating .cs code with a StreamWriter and a StringBuffer. Things to note:
* The Data Layout was conceived based on pre-written code, and then the variables were added in
  * This data was then "demanded" from whoever wanted to call this code
* The layout of writing the code is similar to how the code will be read.

```csharp
using System.Collections.Generic;
using UnityEngine;
using System.Text;
using System.IO;
using UnityEditor;

public static class GeneratedCodeGenerator
{
    public const string nspace = "GeneratedEnums";
    
    public static void Generate( string[] types, Dictionary<string,int>[] data )
    {
        StringBuilder sb = new StringBuilder();

        Include(sb);
        Header(sb, nspace);
         Body(sb, types, data);
        Footer(sb);

        //write to file
        StreamWriter sw = new StreamWriter(Path.Combine(Application.dataPath, "Editor/GeneratedCode.cs"));
        sw.Write(sb);
        sw.Flush();
        sw.Close();

        AssetDatabase.Refresh();
    }

    static void Include( StringBuilder sb )
    {
        //
    }

    static void Header(StringBuilder sb, string nspace )
    {
        sb.AppendLine($"namespace {nspace} {{");
    }

    static void Body(StringBuilder sb, string[] types, Dictionary<string,int>[] valuesPerType )
    {
        for (int i = 0; i < types.Length; ++i)
        {
            sb.AppendLine($"\tpublic enum {types[i]} {{");

            foreach (KeyValuePair<string, int> pair in valuesPerType[i])
            {
                sb.AppendLine($"\t\t{pair.Key} = {pair.Value.ToString()},");
            }
            sb.AppendLine("\t}");
        }
    }

    static void Footer(StringBuilder sb)
    {
        sb.AppendLine("}");
    }
}
```