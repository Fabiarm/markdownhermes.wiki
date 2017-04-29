## Overview
Convert Visual Studio generated XML Comment XML files (using dll file) into flavoured MarkDown. Allows to mark class, interface, struct, method, field, property using __[Documented]__ attribute. To ignore use __[IgnoredDocs]__

## Installation
* Install nuget package *MarkDown.Hermes* in the *NuGet* gallery (https://www.nuget.org)

## Usage
* Add __[Documented]__ attribute to the following artifacts in a project:
  * Class;
  * Struct;
  * Interface;
  * Enum.
* Add __[IgnoreDocs]__ attribute to artifacts to ignore in documentation.

Example:

        /// <summary>
        /// TestEnum desc
        /// </summary>
        [Documented]
        public enum TestEnum
        {
                /// <summary>
                /// Test01 desc enum
                /// </summary>
                Test01,
        
                /// <summary>
                /// Test02 desc enum
                /// </summary>
                [IgnoredDocs]
                Test02
        }

* Build project
* Find *.md files with documentation in the folder [Docs]

Example: File __ITestInterface.md__

### public interface ITestInterface
__Namespace__: MarkDown.TestLibrary
* * *
__Summary__: TestInterface comment

* * *
__Properties__

| Value | Name | Summary | 
| --- | --- | --- | 
| int32 | IntProp2 | IntProp2 in interface | 