<script lang="ts">
  const handleMinimize = () => window.api.controlWindow('minimize')
  const handleMaximize = () => window.api.controlWindow('toggle-maximize')
  const handleClose = () => window.api.controlWindow('close')
</script>

<div class="traffic-lights" aria-label="Window controls">
  <button class="traffic-light close" aria-label="Close window" title="Close" onclick={handleClose}>
    <span aria-hidden="true">×</span>
  </button>
  <button class="traffic-light minimize" aria-label="Minimize window" title="Minimize" onclick={handleMinimize}>
    <span aria-hidden="true">−</span>
  </button>
  <button class="traffic-light maximize" aria-label="Maximize window" title="Maximize or restore" onclick={handleMaximize}>
    <span aria-hidden="true">+</span>
  </button>
</div>

<style lang="scss">
  .traffic-lights {
    flex: 0 0 auto;
    display: flex;
    align-items: center;
    gap: 8px;
    height: 32px;
    padding: 0 10px 0 5px;
    margin-right: 3px;
    view-transition-name: alt-window-controls;

    .traffic-light {
      position: relative;
      display: grid;
      place-items: center;
      width: 13px;
      height: 13px;
      min-width: 13px;
      padding: 0;
      border: 1px solid rgba(0, 0, 0, 0.16);
      border-radius: 50%;
      color: rgba(55, 35, 35, 0.82);
      box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.32), 0 0.5px 1.5px rgba(0, 0, 0, 0.18);
      cursor: default;
      app-region: no-drag;
      transition: filter 120ms ease, transform 120ms ease, box-shadow 120ms ease;

      span {
        opacity: 0;
        font-family: Arial, sans-serif;
        font-size: 10px;
        font-weight: 700;
        line-height: 10px;
        transform: translateY(-0.2px);
      }

      &:hover span {
        opacity: 1;
      }

      &:active {
        transform: scale(0.9);
        filter: brightness(0.92);
      }

      &:focus-visible {
        outline: 2px solid rgba(139, 92, 246, 0.8);
        outline-offset: 3px;
      }
    }

    .close {
      background: #ff5f57;
      border-color: #e0443e;
    }

    .minimize {
      background: #febc2e;
      border-color: #d6a01d;
    }

    .maximize {
      background: #28c840;
      border-color: #1aab29;
    }

    @media (prefers-reduced-motion: reduce) {
      .traffic-light {
        transition: none;
      }
    }
  }
</style>
