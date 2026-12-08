# Configuration overrides

## Introduction
The "configOverrides" feature provided through values.yaml enables operators to modify the "raw"
configuration of certain components. It's purpose is to enable experiments, development and testing
of new features without requiring integration into the Helm chart.

This documentation aims to describe how it works and its limitations.

## Overriding YAML configuration
For components that utilize YAML files for their configuration (most of them), the user should
define a YAML dictionary with their desired additions/modifications. This dictionary will be merged
with the rendered and deserialized version of the configuration file template (before being
serialized into YAML again) - if a value exist in both, the override will take precedece.

The same limitations exists as when supplying multiple values files in Helm: lists/arrays can not
be merged, their content will be replaced by the one defined in the override.

## Example: PDP policies with go-trust 0.32.0 or later
The chart renders no `policies` block for the PDP, and that config starts on go-trust 0.32.0.
An override that adds `policies` is validated strictly from 0.32.0 and the PDP exits at startup
(`Configuration validation failed`) when:

- `default_policy` names a policy with no `constraints` block. State `require_key_binding`
  explicitly.
- `registries.whitelist.actions` maps an action (`pid-provider`, `credential-issuer`, `verifier`,
  `credential-verifier` in this chart) that has no policy of its own under `policies.policies`.
  Either define a policy for each, or set `fail_closed_on_unknown_action: false` to judge those
  actions by `default_policy`.

Both of these start on 0.32.0 (checked against the image with this chart's rendered config):

```yaml
pdp:
  configOverrides:
    main:
      "config.yaml":
        policies:
          default_policy: default
          # Judge the whitelist's mapped actions by the default policy, as before 0.32.0.
          fail_closed_on_unknown_action: false
          policies:
            default:
              registries: [Static-Allowlist, mDOC-IACA]
              constraints:
                require_key_binding: false
```

or one policy per mapped action:

```yaml
pdp:
  configOverrides:
    main:
      "config.yaml":
        policies:
          default_policy: default
          policies:
            default: &p
              registries: [Static-Allowlist, mDOC-IACA]
              constraints: {require_key_binding: false}
            pid-provider: {registries: [Static-Allowlist], constraints: {require_key_binding: false}}
            credential-issuer: {registries: [Static-Allowlist], constraints: {require_key_binding: false}}
            verifier: {registries: [Static-Allowlist], constraints: {require_key_binding: false}}
            credential-verifier: {registries: [Static-Allowlist], constraints: {require_key_binding: false}}
```

`require_key_binding: false` keeps the behaviour of a policy without constraints; set it to `true`
only after checking that the callers of those actions send a key.
