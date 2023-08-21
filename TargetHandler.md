`@TargetHandler` allows any injector to target a handler that was added to the mixin'd class. 

The handler takes in 3 arguments:
- `mixin`: The fully qualified class name for the mixin the handler originates from.
- `name`: The name of the handler method.
- `prefix`: The prefix added to the front of handler methods by Mixin (See this [table](#prefixes) for the prefixes)


## Prefixes
<table>
    <tr>
        <th style="width:150px">Annotation</th>
        <th>Prefix</th>
    </tr>
    <tr>
        <td><b>@Inject</b></td>
        <td>handler</td>
    </tr>
    <tr>
        <td><b>@ModifyArg</b></td>
        <td>modify</td>
    </tr>
    <tr>
        <td><b>@ModifyArgs</b></td>
        <td>args</td>
    </tr>
    <tr>
        <td><b>@ModifyConstant</b></td>
        <td>constant</td>
    </tr>
    <tr>
        <td><b>@ModifyVariable</b></td>
        <td>localvar</td>
    </tr>
    <tr>
        <td><b>@Redirect</b></td>
        <td>redirect</td>
    </tr>
    <tr>
        <td><i>Mixin Extras</i></td>
        <td></td>
    </tr>
    <tr>
        <td><b>@ModifyExpressionValue</b></td>
        <td>modifyExpressionValue</td>
    </tr>
    <tr>
        <td><b>@ModifyReciever</b></td>
        <td>modifyReciever</td>
    </tr>
    <tr>
        <td><b>@ModifyReturnValue</b></td>
        <td>modifyReturnValue</td>
    </tr>
    <tr>
        <td><b>@WrapWithCondition</b></td>
        <td>wrapWithCondition</td>
    </tr>
    <tr>
        <td><b>@WrapOperation</b></td>
        <td>wrapOperation</td>
    </tr>
</table>