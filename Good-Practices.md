# Tips and Tricks to speed up development time with Oppidum

By adding this line to the `mapping.xml` file directly under the `site` element (first level), and by placing some XQuery test scripts _some-scripts.xql_ in a `test` folder at the root of your project's folder, you can invoke it with URLs like `/exist/projects/your-project/test/some-script.xql`

    <!-- ************************************ -->
    <!-- **  test (remove from production) ** -->
    <!-- ************************************ -->
    <item name="test">
      <item name="*" resource="file:///:self"/>
    </item>

Then you can create as many test scripts as you wish, you do not need to add them individually to the mapping. For instance you can use this trick to create a functional test script for each module.