# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Build
go build main.go

# Format (also run by CI on push)
go fmt ./...

# Run tests
go test ./...

# Run a single test
go test ./model/... -run TestName

# Release (uses goreleaser with ldflags for version/commit/date)
goreleaser release
```

AWS credentials must be configured before running — the app uses the default AWS SDK credential chain (env vars, `~/.aws/credentials`, EC2 instance role).

## Architecture

Model-View architecture where controller logic lives in the View (UI) layer. The `ui` package has direct code access to `model`, while the model communicates back to `ui` via Go channels carrying `common.Action` messages.

**Package roles:**
- `main.go` — wires everything together: loads AWS config, creates the `tview.Application`, builds the front-page service tree, and starts the TUI event loop
- `ui/` — view + controller logic for each service; also defines all custom tview wrappers (`ePages`, `eFlex`, `eGrid`, `eTable`, `RadioButtons`, `StatusBar`)
- `model/` — AWS API calls; communicates updates back to `ui` via a per-service `chan common.Action`
- `common/` — shared constants (service IDs, filter names, action type constants), the `Action` struct, and `EStateMachine` (wraps `simple-state-machine` with color for EC2/EBS lifecycle state tracking)

**Service pattern:** Each implemented AWS service has a corresponding struct in `ui/` that embeds `mainUI` and holds a pointer to its model and service-specific data slices:

```go
type ec2Service struct {
    mainUI
    Model     *model.EC2Model
    instances []ec2.Instance
    volumes   []ec2.Volume
}
```

To add a new service: define it in `common/types.go` (service constant + `AWServicesDescriptions` entry + `ServiceChildrenNames`), create `model/<service>.go` and `ui/<service>.go`, and wire it up in `main.go`.

**Custom tview wrappers** in `ui/types.go`: All `e`-prefixed types (lower-case `e`) are custom wrappers around `tview` primitives. They add a page-history stack, help message display (`?` key), TAB focus cycling via `layoutContainer`, and a unified `inputCapturer` key-binding mechanism. Exported methods on these types are prefixed with capital `E` (e.g., `ESwitchToPage`, `EAddItem`).

**State machines** in `common/ec2.go`: EC2 instances and EBS volumes use `EStateMachine` (wrapping `simple-state-machine`) to validate lifecycle transitions and track display color. The view fires named triggers (e.g., `"Start"`, `"Stop"`, `"Attach"`) against the state machine before calling AWS APIs.

**Currently implemented services:** EC2 (Instances + Volumes) and IAM (partial).
