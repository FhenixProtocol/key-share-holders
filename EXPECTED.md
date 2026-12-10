# Expected values for release v1.0.9

Rendered by `.github/workflows/release.yml` from the same inputs as `values.tfvars`.
Do not edit by hand. The next release overwrites this file.

Check every line below against your own `terraform plan` and your `verify/` output. If
one string differs, stop and send us the output. Do not repair anything by hand.

The **source commit** column is the exception: it is proven by your plan rather than
printed by it, and it never reaches a CEL. Read it back with
`terraform output provenance_verified`.

Fhenix compute project: `fhenix-mainnet`.

keygen is the write gate. teecryptor reads `cofhe-tee-fhe-priv` and zee-k reads
`cofhe-tee-zk-signer`. A reader row marked *previous* is the previous release's image,
kept while an upgrade is in progress.

| Image | Digest | Source commit |
|---|---|---|
| keygen (write gate) | `sha256:781096676f8f7ad690e50b6cc58974b00f581d7f168e46bfb0d7a65a087fcc35` | `4a816b9090ded5ef8f6be75cb067fc7c20c7a9dc` |
| teecryptor | `sha256:69e26a0c6300e32878e1ab735592d357c7bcfdc978cff3206a5d3840d945179a` | `7099fc89bb8ac423aca281c23a32b1ac5acca371` |
| zee-k | `sha256:2a4b3326198fd4f5a103156c2e3ae383eb4a3256a1e8ad8f9836f1ccc27b82f1` | `e597481b965c346862fba87c2e4764ce173bb58e` |
| zee-k, previous | `sha256:7f757e6abcd4ff49e0c67e825505d2cd9f019f1a6a8649fc7a0257c5b9113fe1` | `91d81d3df5618a01106c2f345a6fa1eab91cc0de` |

This tag also carries the signed proof for each digest above, in `partner/bundles`:

```
keygen-781096676f8f7ad690e50b6cc58974b00f581d7f168e46bfb0d7a65a087fcc35.jsonl
teecryptor-69e26a0c6300e32878e1ab735592d357c7bcfdc978cff3206a5d3840d945179a.jsonl
zee-k-2a4b3326198fd4f5a103156c2e3ae383eb4a3256a1e8ad8f9836f1ccc27b82f1.jsonl
zee-k-7f757e6abcd4ff49e0c67e825505d2cd9f019f1a6a8649fc7a0257c5b9113fe1.jsonl
```

Your apply reads those files. It calls no GitHub API. If one is absent, the check
downloads it from `api.github.com` instead, and the result is the same.

## What changes from v1.0.8

Changed: zee-k

| Pin | v1.0.8 | v1.0.9 | |
|---|---|---|---|
| Fhenix compute project | `fhenix-mainnet` | `fhenix-mainnet` | unchanged |
| keygen (write gate) | `sha256:781096676f8f7ad690e50b6cc58974b00f581d7f168e46bfb0d7a65a087fcc35` | `sha256:781096676f8f7ad690e50b6cc58974b00f581d7f168e46bfb0d7a65a087fcc35` | unchanged |
| keygen source commit | `4a816b9090ded5ef8f6be75cb067fc7c20c7a9dc` | `4a816b9090ded5ef8f6be75cb067fc7c20c7a9dc` | unchanged |
| teecryptor (read gate on cofhe-tee-fhe-priv) | `sha256:69e26a0c6300e32878e1ab735592d357c7bcfdc978cff3206a5d3840d945179a` from `7099fc89bb8ac423aca281c23a32b1ac5acca371` | `sha256:69e26a0c6300e32878e1ab735592d357c7bcfdc978cff3206a5d3840d945179a` from `7099fc89bb8ac423aca281c23a32b1ac5acca371` | unchanged |
| zee-k (read gate on cofhe-tee-zk-signer) | (absent) | `sha256:2a4b3326198fd4f5a103156c2e3ae383eb4a3256a1e8ad8f9836f1ccc27b82f1` from `e597481b965c346862fba87c2e4764ce173bb58e` | **ADDED** |
| zee-k, previous (read gate on cofhe-tee-zk-signer) | `sha256:7f757e6abcd4ff49e0c67e825505d2cd9f019f1a6a8649fc7a0257c5b9113fe1` from `91d81d3df5618a01106c2f345a6fa1eab91cc0de` | `sha256:7f757e6abcd4ff49e0c67e825505d2cd9f019f1a6a8649fc7a0257c5b9113fe1` from `91d81d3df5618a01106c2f345a6fa1eab91cc0de` | unchanged |

Your plan must show exactly the **CHANGED**, **ADDED** and **REMOVED** rows above
taking effect, and nothing else. If a pin marked *unchanged* appears in your plan,
or a resource is added, destroyed or no longer managed and this table does not
explain it, stop and send us the plan.

## Your plan

If this is your **first** apply, expect **17 to add, 0 to change, 0 to destroy**:
14 fixed resources, plus one read binding per reader digest in the table above. Four
more are added if you apply with `-var grant_write_access=true`, which we ask for only
around a key ceremony: on each secret, the write binding and the version-list binding.
Two more are added with `-var grant_reshare_read=true`, only around a reshare. Your
plan also shows a `provenance_verified` output; that is the proof the provenance check
ran.

If you are **upgrading** from an earlier tag, the table above is the authority: your
plan must show those CHANGED, ADDED and REMOVED rows taking effect and nothing else.
<!-- FIRST-LIST-RELEASE -->
A *First release with image lists* block above, if present, adds its own lines.

What each row does to the plan, and which bindings a new keygen digest replaces, is in
*Apply a later release* in `PARTNER_GUIDE.md`. The destroys there are expected.

## Your verify run

The two `_granted` lines print `true` only while you apply with those flags.

```
  + SUCCESS = {
      + partner_project      = "<your-project>"
      + read_gates_pin       = {
          + teecryptor = [
              + "sha256:69e26a0c6300e32878e1ab735592d357c7bcfdc978cff3206a5d3840d945179a",
            ]
          + zee-k      = [
              + "sha256:2a4b3326198fd4f5a103156c2e3ae383eb4a3256a1e8ad8f9836f1ccc27b82f1",
              + "sha256:7f757e6abcd4ff49e0c67e825505d2cd9f019f1a6a8649fc7a0257c5b9113fe1",
            ]
        }
      + reshare_read_granted = false
      + write_access_granted = false
      + write_gate_pins      = "sha256:781096676f8f7ad690e50b6cc58974b00f581d7f168e46bfb0d7a65a087fcc35"
    }
```
