The tkseal `diff PATH` command is used to show the difference between the local `plain_secrets.json` file and the current Opaque Kubernetes secrets associated with `a Tanka environment path`. The underlying workflow for this command relies on three primary modules: 

* Configuration, 
* SecretState
* Diff

Based on the implementation plan detailed in the sources, here is the workflow and features of the `tkseal diff` command:

• **Primary Goal**: Shows what changes would be applied in the Kubernetes cluster based on the local plain_secrets.json file.

--------------------------------------------------------------------------------
**Branch 1**: Initialization & Prerequisites (**CLI Integration**)
* _Input Handling_:
    ◦ Requires a PATH argument (the path to the Tanka environment directory).
* _Dependency Check_:
   * Must verify the existence of required CLI dependencies:
        * `kubectl.`
        * `Grafana Tanka (tk).`
        * `kubeseal.`
    ◦ If dependencies are missing, an error is raised, and the user is advised to run tkseal ready.
* _User Notification_:
    * Prints an informational message to the user: "This shows what would change in the cluster based on `plain_secrets.json`".

<img width="1154" height="359" alt="image" src="https://github.com/user-attachments/assets/8248cf5f-a013-4001-8373-4eaae38fb6ee" />


--------------------------------------------------------------------------------
**Branch 2**: Secret State Management (**SecretState Module**)
* **Purpose**: Coordinates state between local files and the Kubernetes cluster.
 * _Path Normalization_:
    * Normalizes the input path (e.g., removes trailing slashes or .jsonnet extensions).
 * _Local File Access (Source of Changes)_:
    * Defines the path to `plain_secrets.json`.
    * Reads `plain_secrets` content from the file.
    * Feature: Returns an empty string if `plain_secrets.json` is missing.
* _Cluster Access (Target State)_:
    * Retrieves kube_secrets (Opaque Kubernetes secrets) by calling `Secrets.for_tk_env`.
    * Converts the retrieved secrets into a JSON string format.
• _Environment Context Delegation_:
    * Retrieves the Kubernetes context from the Tanka environment.
    * Retrieves the Kubernetes namespace from the Tanka environment.

e.g. Run `tk status .` and see what looks the output like
> ```Context: {cluster_name}
> Cluster: {cluster_name}
> Environment:
>   APIServer: https://{cluster}.kubernetes.hathitrust.org
>   ApplyStrategy: server
>   ContextNames: []
>   DiffStrategy: server
>   ExpectVersions: map[Tanka:]
>   ExportJsonnetImplementation: 
>   InjectLabels: false
>   Namespace: {namespace_name}
>   ResourceDefaults: map[Annotations:map[] Labels:map[]]
>   TankaEnvLabelFromFields: []
> Resources:
>   NAMESPACE            OBJECTSPEC
>   {namespace_name}    ConfigMap/{config_1}
>   {namespace_name}    PersistentVolumeClaim/{condif_1_persVol}
>   {namespace_name}    Service/{service_1}
>   {namespace_name}    Deployment/{deployment_1}
>   {namespace_name}    SealedSecret/{service_1_sealedSecret}```

<img width="1027" height="336" alt="image" src="https://github.com/user-attachments/assets/dfc06d57-7881-4b51-8697-de358a3eb008" />

--------------------------------------------------------------------------------
**Branch 3**: Comparison & Output Features (**Diff Module**)
* _Core Function_: Compares two text strings (secrets) and displays differences.
* _Primary Comparison Mode_ (plain()):
    * This is the mode executed by `tkseal diff PATH`.
    * _Comparison Direction_: Shows changes that would be made to the cluster by the local plain secrets.
    * _Input Order_: Compares `secret_state.kube_secrets` (as from_text) against `secret_state.plain_secrets` (as to_text).
    * _Visualization_: Generates a unified diff using `difflib.unified_diff`.
    * _Feature_: Specifically shows additions (+) when comparing the cluster state to the local file.
* **Output Handling**:
    * Feature: No Differences Message: If the generated diff is empty, it prints the message: "No differences".
* _Secondary Comparison Mode_ (Internal Feature: pull()):
    * Although not the primary function of `tkseal diff` in the CLI, the Diff module supports a reverse comparison.
    * Comparison Direction: Shows changes that pulling Kubernetes secrets into the local `plain_secrets.json` would make.
    * Input Order: Compares `secret_state.plain_secrets` (as from_text) against `secret_state.kube_secrets` (as to_text).
    * Visualization: Specifically shows removals (-) when the local file differs from the cluster secrets in this mode

<img width="989" height="342" alt="image" src="https://github.com/user-attachments/assets/177ef2eb-7820-4cbb-98ab-1c88bda084fd" />
