# Mac Mini + OpenClaw Setup Plan

## Prerequisites (already done)

- [x] IAM user with access key
- [x] Bedrock responding to a test invoke
- [x] Budget + billing alarm active
- [x] SNS subscription confirmed
- [x] OpenClaw config file ready to go

---

## Mac Mini Initial Setup (~30 min)

- [ ] Unbox, power on, run through macOS setup
- [ ] System Settings → General → Software Update — install any pending updates
- [ ] Install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- [ ] Install prerequisites:

```bash
brew install node git awscli
node -v   # Need Node 22+
aws --version
```

## Configure AWS Credentials on Mac Mini (~5 min)

- [ ] Add to `~/.zshrc`:

```bash
export AWS_ACCESS_KEY_ID="your-key-from-sunday"
export AWS_SECRET_ACCESS_KEY="your-secret-from-sunday"
export AWS_REGION="eu-west-2"
```

- [ ] `source ~/.zshrc`
- [ ] Verify: `aws sts get-caller-identity`
- [ ] Verify Bedrock: `aws bedrock list-foundation-models --region eu-west-2 --query "modelSummaries[?contains(modelId,'qwen')]" --output table`

## Install OpenClaw (~15 min)

```bash
npm install -g openclaw@latest
openclaw --version    # confirm installed
```

Then run the onboarding wizard:

```bash
openclaw onboard
```

During onboarding:
- [ ] Choose **Manual** mode (not Quickstart — you want Bedrock, not Anthropic direct)
- [ ] When asked for provider, select **Skip for now** (we'll configure manually)
- [ ] When asked for model, select **Keep Current** (we'll override in config)

## Apply Bedrock Config (~10 min)

- [ ] Locate your OpenClaw config file (typically `~/.openclaw/config.json` or the onboarding wizard will tell you)
- [ ] Merge in the Bedrock provider config:

```json
{
  "models": {
    "bedrockDiscovery": {
      "enabled": true,
      "region": "eu-west-2",
      "providerFilter": ["qwen"],
      "refreshInterval": 3600,
      "defaultContextWindow": 131072,
      "defaultMaxTokens": 8192
    },
    "providers": {
      "amazon-bedrock": {
        "baseUrl": "https://bedrock-runtime.eu-west-2.amazonaws.com",
        "api": "bedrock-converse-stream",
        "auth": "aws-sdk",
        "models": [
          {
            "id": "qwen.qwen3-32b-v1:0",
            "name": "Qwen3 32B (Bedrock)",
            "reasoning": true,
            "input": ["text"],
            "cost": {
              "input": 0.00015,
              "output": 0.0006,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": 131072,
            "maxTokens": 8192
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "amazon-bedrock/qwen.qwen3-32b-v1:0"
      }
    }
  }
}
```

## Security Hardening (~10 min)

**Critical**: Lock down the Canvas Host binding.

- [ ] In your OpenClaw config, set:

```json
{
  "gateway": {
    "bind": "loopback"
  }
}
```

This prevents other devices on your network from accessing the OpenClaw interface.

- [ ] Review any default skills — disable anything you don't need yet
- [ ] Don't expose any ports to the internet

## Test End-to-End (~15 min)

- [ ] Start OpenClaw:

```bash
openclaw gateway start
openclaw gateway status
openclaw doctor
```

- [ ] Run a simple test:

```bash
openclaw run "What is 2 + 2? Respond in one sentence."
```

- [ ] Check it's hitting Bedrock (not a local model or Anthropic):

```bash
openclaw logs --follow
```

Look for the model ID `qwen.qwen3-32b-v1:0` in the logs.

- [ ] Run a slightly more complex test:

```bash
openclaw run "Write a Python function that checks if a string is a palindrome. Include a docstring."
```

- [ ] Check AWS Cost Explorer (may take a few hours to show) to confirm charges appear under Bedrock

## Set Up as Daemon (Optional, ~5 min)

```bash
openclaw install-daemon
openclaw gateway status
```

## Final Checkpoint

- [ ] Mac mini set up with Node 22+, AWS CLI, Homebrew
- [ ] AWS credentials working on the Mac mini
- [ ] OpenClaw installed and configured for Bedrock
- [ ] Gateway bound to loopback (not 0.0.0.0)
- [ ] Successful test request through Qwen3-32B on Bedrock
- [ ] Budget and alarm confirmed working

---

## Troubleshooting

**OpenClaw can't find the model**
- Check `openclaw doctor` output
- Verify `AWS_REGION` matches your config
- Try `us-east-1` if `eu-west-2` doesn't have Qwen3-32B

**Bedrock returns AccessDeniedException**
- Check IAM policy is attached to the correct user
- Ensure the budget auto-deny hasn't already kicked in (unlikely at this stage)
- Verify model access is enabled in the Bedrock console

**OpenClaw installed but `openclaw` command not found**
- Check: `npm prefix -g` — is that bin dir in your PATH?
- Add to `~/.zshrc`: `export PATH="$(npm prefix -g)/bin:$PATH"`

**High token usage / unexpected costs**
- OpenClaw is agentic — each task can trigger 5-10 API calls
- Start new sessions regularly to avoid context accumulation
- Monitor via: `aws ce get-cost-and-usage` or the AWS Cost Explorer console

---

## Estimated Costs

| Item | Monthly Cost |
|---|---|
| Bedrock Qwen3-32B (light use) | < £5 |
| Bedrock Qwen3-32B (moderate daily use) | £5–20 |
| AWS account (no other services) | £0 |
| Mac mini (electricity) | ~£3–5 |
| **Hard cap** | **$100 / ~£80** |
