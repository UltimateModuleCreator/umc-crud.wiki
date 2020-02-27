Using this module does not mean you will not have to write anymore code. You still have to.

Here is a list of what you usually write and what is covered by this module

<table>
    <tr>
        <th>File</th>
        <th>Without Umc_Crud</th>
        <th>With Umc_Crud</th>
    </tr>
    <tr>
        <td colspan="3"><strong>Intrafaces</strong></td>
    </tr>
    <tr>
        <td>Entity interface (`[Vendor]\[Module]\Api\Data\[Entity]Interface`)</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Entity interface (`[Vendor]\[Module]\Api\Data\[Entity]Interface`)</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Entity search results interface (`[Vendor]\[Module]\Api\Data\[Entity]SearchResultsInterface`)</td>
        <td>Maybe</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Entity repository interface (`[Vendor]\[Module]\Api\[Entity]RespoitoryInterface`)</td>
        <td>Yes</td>
        <td>Yes - split into 2 interfaces (Repository and ListRepository)<sup>1</sup></td>
    </tr>
    <tr>
        <td colspan="3"><strong>Admin blocks</strong></td>
    </tr>
    <tr>
        <td>Admin form "Back" button (`[Vendor]\[Module]\Block\Adminhtml\[Entity]\BackButton`)</td>
        <td>Yes</td>
        <td>No. Just di.xml configuration</td>
    </tr>
    <tr>
        <td>Admin form "Reset" button (`[Vendor]\[Module]\Block\Adminhtml\[Entity]\ResetButton`)</td>
        <td>Yes</td>
        <td>No. Just di.xml configuration</td>
    </tr>
    <tr>
        <td>Admin form "Delete" button (`[Vendor]\[Module]\Block\Adminhtml\[Entity]\DeleteButton`)</td>
        <td>Yes</td>
        <td>No. Just di.xml configuration</td>
    </tr>
    <tr>
        <td>Admin form "Save" button (`[Vendor]\[Module]\Block\Adminhtml\[Entity]\SaveButton`)</td>
        <td>Yes</td>
        <td>No. Just di.xml configuration</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Admin controllers</strong></td>
    </tr>
    <tr>
        <td>Delete (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\Delete`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>Edit (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\Edit`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>Index (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\Index`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>InlineEdit (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\InlineEdit`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>MassDelete (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\MassDelete`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>Save (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\Save`)</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td>Image / File uploads (`[Vendor]\[Module]\Controller\Adminhtml\[Entity]\Image\Upload`) - or any other  name</td>
        <td>Yes</td>
        <td>yes but almost empty<sup>2</sup></td>
    </tr>
    <tr>
        <td colspan="3"><strong>Models</strong></td>
    </tr>
    <tr>
        <td>Data model (`[Vendor]\[Module]\Model\[Entity]`)</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Repository model (`[Vendor]\[Module]\Model\[Entity]Repository`)</td>
        <td>Yes</td>
        <td>No <sup2>3</sup2></td>
    </tr>
    <tr>
        <td colspan="3"><strong>Resource Models</strong></td>
    </tr>
    <tr>
        <td>Entity resource model (`[Vendor]\[Module]\Model\ResourceModel\[Entity]`)</td>
        <td>Yes</td>
        <td>Yes, but very small. di.xml configuration is required</td>
    </tr>
    <tr>
        <td>Entity collection resource model (`[Vendor]\[Module]\Model\ResourceModel\[Entity]\Collection`)</td>
        <td>Yes</td>
        <td>Yes, but very small. di.xml configuration is required</td>
    </tr>
    <tr>
        <td>Entity grid collection resource model (`[Vendor]\[Module]\Model\ResourceModel\[Entity]\Grid\Collection`)</td>
        <td>Yes</td>
        <td>No. di.xml configuration is required</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Ui Classes</strong></td>
    </tr>
    <tr>
        <td>Form data provider ('[Vendor]\[Module]\Model\[Entity]\DataProvider')</td>
        <td>Yes</td>
        <td>No. di.xml configuration is required</td>
    </tr>
    <tr>
        <td>Actions column ('[Vendor]\[Module]\Ui\Component\Listing\[Entity]\ActionsColumn')</td>
        <td>Yes</td>
        <td>No. di.xml configuration is required</td>
    </tr>
    <tr>
        <td>Image column</td>
        <td>Yes if you have an image upload field</td>
        <td>No. di.xml configuration is required</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Layout files</strong></td>
    </tr>
    <tr>
        <td>Admin index layout file `view/adminhtml/layout/[module]_[entity]_index`</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Admin edit layout file `view/adminhtml/layout/[module]_[entity]_edit`</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Ui Components</strong></td>
    </tr>
    <tr>
        <td>Admin list `view/adminhtml/ui_compoennt/[module]_[entity]_listing`</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Admin edit  `view/adminhtml/ui_compoennt/[module]_[entity]_form`</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Configuration files</strong></td>
    </tr>
    <tr>
        <td>etc/di.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/adminhtml/di.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/adminhtml/routes.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/adminhtml/menu.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/db_schema.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/acl.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>etc/module.xml</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Helpers</strong></td>
    </tr>
    <tr>
        <td>Any helper you can thing of</td>
        <td>No. You should never create / use helpers</td>
        <td>No. You should never create / use helpers</td>
    </tr>
    <tr>
        <td colspan="3"><strong>Unit tests</strong></td>
    </tr>
    <tr>
        <td colspan="3"><strong>Yes. You should always write unit tests</strong></td>
    </tr>
</table>
<sup>1</sup> - In my experience I don't think I ever had to retrieve / delete a single instance of an entity and a list of instances the same entity at the same time. That's why I split the repository into 2 parts.
 - one that takes care of handling one single instance (get, delete, save)
 - one that takes care of retrieving a list of entities (getList)

<sup>2</sup> - You need to extend the corresponding controller from the Umc_Crud module and just add this inside it  `public const ADMIN_RESOURCE = '[id of the acl resource here]';`. Some di.xml configuration is required.
<sup>3</sup> - Two repository classes that implement the interfaces from <sup>1</sup>  will be autogenerated. The only difference is that they are called `[Entity]Repo` and `[Entity]ListRepo` instead of `EntityRepository`.
