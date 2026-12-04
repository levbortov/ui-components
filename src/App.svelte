<script lang="ts">
 import { Button, Input, Field, FieldLabel, FieldDescription, FieldError, Checkbox, Select, SelectTrigger, SelectValue, SelectContent, SelectItem, Dialog, DialogTrigger, DialogBackdrop, DialogContent, DialogTitle, DialogDescription, DialogClose, Separator, Badge, Table, TableCaption, TableHeader, TableBody, TableRow, TableHead, TableCell, Card, CardHeader, CardContent, CardFooter, Alert, AlertTitle, AlertDescription, Progress, Spinner, Textarea, RadioGroup, Radio, Switch, Slider, SliderControl, SliderTrack, SliderIndicator, SliderThumb, SliderValue, Tabs, TabsList, TabsTab, TabsPanel, Menu, MenuTrigger, MenuContent, MenuItem, Popover, PopoverTrigger, PopoverContent, PopoverTitle, PopoverDescription, PopoverClose, Tooltip, TooltipTrigger, TooltipContent } from './lib';
 type Settings = { name: string; access: string; notifications: boolean };
 let saved = $state<Settings>({name:'Default workspace',access:'private',notifications:true});
 let draftName = $state('Default workspace');
 let draftAccess = $state<string|null>('private');
 let draftNotifications = $state<boolean|'indeterminate'>(true);
 let modalName = $state('Default workspace');
 let modalAccess = $state<string|null>('private');
 let dialogOpen = $state(false);
 let hasSaved = $state(false);
 let formVersion = $state(0);
 let showActivityDetails = $state(false);
 let checkRunning = $state(false);
 let checkMessage = $state('Ready to check.');
 let checkError = $state('');
 let completedSteps = $state(2);
 let navTab = $state<string|null>('overview');
 let navAction = $state('No action selected.');
 let navNote = $state('Local note');
 let controlsNotice = $state('No preferences submitted.');
 function submitPreferences(event: SubmitEvent) { event.preventDefault(); const data = new FormData(event.currentTarget as HTMLFormElement); controlsNotice = JSON.stringify(Object.fromEntries(data)); }
 function startCheck() { checkRunning = true; checkMessage = 'Checking workspace…'; checkError = ''; }
 function completeCheck() { checkRunning = false; checkMessage = 'Check completed successfully.'; }
 function failCheck() { checkRunning = false; checkMessage = 'Check stopped.'; checkError = 'Check failed. Try again.'; }
 const choices = [{value:'private',label:'Private'},{value:'team',label:'Team'},{value:'public',label:'Public'},{value:'restricted',label:'Restricted (unavailable)',disabled:true}];
 const notice = $derived(hasSaved ? 'Saved: ' + saved.name + ' · ' + saved.access + ' · notifications: ' + (saved.notifications ? 'on' : 'off') : 'No changes saved.');
 function save(event: SubmitEvent) {
   event.preventDefault();
   const data = new FormData(event.currentTarget as HTMLFormElement);
   saved = {name:String(data.get('workspace') ?? ''),access:String(data.get('access') ?? ''),notifications:data.has('notifications')};
   hasSaved = true;
 }
 function reset(event: Event) {
   event.preventDefault();
   draftName = saved.name;
   draftAccess = saved.access;
   draftNotifications = saved.notifications;
   // Recreate only form controls to clear SDK validation state; keep Reset focused.
   formVersion += 1;
 }
 function prepareDialog(open: boolean) {
   if (open) { modalName = saved.name; modalAccess = saved.access; }
 }
 function apply(event: SubmitEvent) {
   event.preventDefault();
   const data = new FormData(event.currentTarget as HTMLFormElement);
   saved = {...saved,name:String(data.get('workspace') ?? ''),access:String(data.get('access') ?? '')};
   draftName = saved.name;
   draftAccess = saved.access;
   hasSaved = true;
   formVersion += 1;
   dialogOpen = false;
 }
</script>
{#snippet accessOptions()}
 <SelectTrigger><SelectValue placeholder="Choose access" /></SelectTrigger>
 <SelectContent>{#each choices as choice (choice.value)}<SelectItem value={choice.value} disabled={choice.disabled}>{choice.label}</SelectItem>{/each}</SelectContent>
{/snippet}
{#snippet accessField(name: string, initial: string)}
 <Field {name}>
  <FieldLabel>Access level</FieldLabel>
  <Select defaultValue={initial} required>
   {@render accessOptions()}
  </Select>
  <FieldError match="valueMissing">Choose an access level.</FieldError>
 </Field>
{/snippet}
<main class="ui-typography">
 <header class="mast"><span>UI COMPONENTS / 05</span><span>22 / 22</span></header>
 <h1>Workspace settings</h1>
 <p class="intro">Pilot implementation · Native HTML and UI SDK</p>
 <section class="panel" aria-label="Workspace settings">
  <form onsubmit={save} onreset={reset} class="stack">
   {#key formVersion}
   <Field name="workspace"><FieldLabel>Workspace name</FieldLabel><Input bind:value={draftName} required/><FieldDescription>Displayed to all workspace members.</FieldDescription><FieldError match="valueMissing">Enter a workspace name.</FieldError></Field>
   <Field name="access"><FieldLabel>Access level</FieldLabel><Select bind:value={draftAccess} required>{@render accessOptions()}</Select><FieldError match="valueMissing">Choose an access level.</FieldError></Field>
   <label class="checkline"><Checkbox name="notifications" value="yes" bind:checked={draftNotifications}/> Enable notifications</label>
   {/key}
   <div class="actions"><Button type="reset">Reset</Button><Button type="submit" variant="primary">Save changes</Button></div>
   <p class="status" role="status">{notice}</p>
  </form>
  <div class="dialog-row">
   <Dialog bind:open={dialogOpen} onOpenChange={prepareDialog}>
    <DialogTrigger id="edit-trigger">Edit in dialog</DialogTrigger><DialogBackdrop/>
    <DialogContent>
     <DialogTitle>Edit workspace</DialogTitle><DialogDescription>Change the workspace name and access level in a modal.</DialogDescription>
     <form class="stack" onsubmit={apply}>
      <Field name="workspace"><FieldLabel>Workspace name</FieldLabel><Input bind:value={modalName} required/><FieldError match="valueMissing">Enter a name.</FieldError></Field>
      <Field name="access"><FieldLabel>Access level</FieldLabel><Select bind:value={modalAccess} required>{@render accessOptions()}</Select><FieldError match="valueMissing">Choose an access level.</FieldError></Field>
      <div class="actions"><DialogClose>Cancel</DialogClose><Button type="submit" variant="primary">Apply</Button></div>
     </form>
    </DialogContent>
   </Dialog>
  </div>
 </section>
 <section class="samples" aria-labelledby="samples-title">
  <h2 id="samples-title">States</h2>
  <div class="sample-grid">
   <div class="stack sample-stack">
    <h3>Button</h3><div class="buttons"><Button variant="primary">Primary</Button><Button>Secondary</Button><Button disabled>Disabled</Button></div>
    <h3>Checkbox</h3>
    <label class="checkline"><Checkbox defaultChecked={false}/> Unchecked</label>
    <label class="checkline"><Checkbox defaultChecked/> Checked</label>
    <label class="checkline"><Checkbox defaultChecked="indeterminate"/> Mixed</label>
    <label class="checkline"><Checkbox defaultChecked disabled/> Disabled checked</label>
   </div>
   <div class="stack sample-stack">
    <h3>Input / Field</h3>
    <Field invalid><FieldLabel>Invalid field</FieldLabel><Input placeholder="Required"/><FieldError match>Enter a value.</FieldError></Field>
    <Field><FieldLabel>Read only</FieldLabel><Input defaultValue="Read only" readonly/></Field>
    <Field disabled><FieldLabel>Disabled</FieldLabel><Input defaultValue="Disabled"/></Field>
    <h3>Select</h3>{@render accessField('sample-access','team')}
    <Field disabled><FieldLabel>Disabled select</FieldLabel><Select defaultValue="private"><SelectTrigger><SelectValue/></SelectTrigger><SelectContent><SelectItem value="private">Private</SelectItem></SelectContent></Select></Field>
   </div>
  </div>
 </section>
 <section class="information-samples" aria-labelledby="information-title">
  <h2 id="information-title">Information display</h2>
  <Card id="summary-card" role="region" aria-labelledby="summary-title">
   <CardHeader>
    <h3 id="summary-title">Workspace overview</h3>
    <p class="ui-text-muted">Saved configuration and activity.</p>
   </CardHeader>
   <CardContent>
    <div class="info-status"><Badge>Local</Badge><Badge variant="success">Active</Badge><Separator orientation="vertical" decorative/><Badge variant="warning">Pending</Badge><Badge variant="danger">Failed</Badge></div>
    <Separator decorative style="margin-block:var(--ui-space-3)"/>
    <!-- svelte-ignore a11y_no_noninteractive_tabindex (Named scroll region must be keyboard-scrollable.) -->
    <div class="ui-table-scroll" tabindex="0" role="region" aria-label="Workspace activity">
     <Table id="activity-table">
      <TableCaption>Activity summary</TableCaption>
      <TableHeader><TableRow><TableHead scope="col">Resource</TableHead><TableHead scope="col">Status</TableHead><TableHead scope="col" numeric>Count</TableHead></TableRow></TableHeader>
      <TableBody>
       <TableRow><TableHead scope="row">Members</TableHead><TableCell><Badge variant="success">Active</Badge></TableCell><TableCell numeric>12</TableCell></TableRow>
       <TableRow><TableHead scope="row">Requests</TableHead><TableCell><Badge variant="warning">Pending</Badge></TableCell><TableCell numeric>3</TableCell></TableRow>
       <TableRow><TableHead scope="row">Jobs</TableHead><TableCell><Badge variant="danger">Failed</Badge></TableCell><TableCell numeric>1</TableCell></TableRow>
      </TableBody>
     </Table>
    </div>
   </CardContent>
   <CardFooter><div class="info-status"><small class="ui-text-muted">Stored locally · <code>workspace/config</code></small><Button aria-expanded={showActivityDetails} aria-controls="activity-details" onclick={()=>{showActivityDetails = !showActivityDetails;}}>{showActivityDetails ? "Hide details" : "Show details"}</Button></div><p id="activity-details" hidden={!showActivityDetails} class="ui-text-small">Example data for the component catalog; no external service is connected.</p></CardFooter>
  </Card>
  <div class="type-sample ui-typography" aria-label="Typography and separators">
   <h3>Typography</h3>
   <p>System typography, <strong>bold emphasis</strong>, <em>italic text</em> and <code>monospace</code>.</p>
   <ul><li>Semantic list item</li><li>Native HTML structure</li></ul>
   <p class="ui-text-small ui-text-muted">Secondary information · <span class="ui-text-numeric">0123456789</span></p>
   <Separator aria-label="Typography section boundary"/>
   <div class="info-status"><span>Read</span><Separator orientation="vertical" aria-label="Permission boundary"/><span>Write</span></div>
  </div>
 </section>
 <section class="feedback-samples" aria-labelledby="feedback-title">
  <h2 id="feedback-title">Feedback</h2>
  <div class="feedback-grid">
   <Alert><AlertTitle>Information</AlertTitle><AlertDescription>Changes are stored locally.</AlertDescription></Alert>
   <Alert variant="success"><AlertTitle>Success</AlertTitle><AlertDescription>Configuration saved.</AlertDescription></Alert>
   <Alert variant="warning"><AlertTitle>Warning</AlertTitle><AlertDescription>Some requests are still pending.</AlertDescription></Alert>
   <Alert variant="danger"><AlertTitle>Error</AlertTitle><AlertDescription>One job needs attention.</AlertDescription></Alert>
  </div>
  <Card id="progress-example">
   <CardHeader><h3>Task progress</h3><p class="ui-text-muted">Local demonstration; no external task is running.</p></CardHeader>
   <CardContent>
    <div class="feedback-stack">
     <div class="progress-label"><label for="task-progress">Completed steps</label><span class="ui-text-numeric">{completedSteps} / 4</span></div>
     <Progress id="task-progress" value={completedSteps} max={4}/>
     <div class="buttons"><Button onclick={()=>{completedSteps = Math.min(4, completedSteps + 1);}} disabled={completedSteps === 4}>Advance</Button><Button onclick={()=>{completedSteps = 0;}}>Restart</Button></div>
     <Separator decorative/>
     <label for="unknown-progress">Waiting for response — progress unknown</label>
     <Progress id="unknown-progress"/>
     <Spinner label="Waiting for response…"/>
    </div>
   </CardContent>
  </Card>
  <Card id="loading-example">
   <CardHeader><h3>Loading composition</h3><p class="ui-text-muted">Simulated check: start, then complete or fail.</p></CardHeader>
   <CardContent>
    <div class="feedback-stack">
     <div class="buttons">
      <Button id="run-check" variant="primary" disabled={checkRunning} aria-busy={checkRunning} onclick={startCheck}><span class="loading-slot" class:loading-hidden={!checkRunning}><Spinner decorative/></span>Run check</Button>
      <Button id="complete-check" disabled={!checkRunning} onclick={completeCheck}>Complete check</Button>
      <Button id="fail-check" disabled={!checkRunning} onclick={failCheck}>Fail check</Button>
     </div>
     <Alert id="check-status" role="status" variant={checkRunning ? 'neutral' : checkMessage.startsWith('Check completed') ? 'success' : 'neutral'}><AlertDescription>{checkMessage}</AlertDescription></Alert>
     <div id="check-error" role="alert" style={checkError ? undefined : "position:absolute;inline-size:1px;block-size:1px;overflow:hidden;clip-path:inset(50%)"}>{#if checkError}<Alert variant="danger"><AlertTitle>Error</AlertTitle><AlertDescription>{checkError}</AlertDescription></Alert>{/if}</div>
    </div>
   </CardContent>
  </Card>
 </section>
 <section class="control-samples" aria-labelledby="controls-title">
  <h2 id="controls-title">Controls and input</h2>
  <Card>
   <CardHeader><h3>Workspace preferences</h3><p class="ui-text-muted">Local form with SDK controls.</p></CardHeader>
   <CardContent>
    <form id="preferences-form" class="stack" onsubmit={submitPreferences}>
     <Field name="description"><FieldLabel>Workspace description</FieldLabel><Textarea defaultValue="Local workspace" rows={3} required/><FieldDescription>Describe the purpose of this workspace.</FieldDescription><FieldError match="valueMissing">Enter a description.</FieldError></Field>
     <Field name="mode"><FieldLabel>Working mode</FieldLabel><RadioGroup defaultValue="standard" required>
      <label class="checkline"><Radio value="standard"/> Standard</label>
      <label class="checkline"><Radio value="quiet"/> Quiet</label>
      <label class="checkline"><Radio value="restricted" disabled/> Restricted (unavailable)</label>
     </RadioGroup><FieldError match="valueMissing">Choose a working mode.</FieldError></Field>
     <label class="checkline"><Switch name="autosave" value="yes" defaultChecked/> Auto-save</label>
     <Field name="density"><FieldLabel>Density</FieldLabel><Slider defaultValue={40} min={0} max={100} step={10}>
      <SliderControl><SliderTrack><SliderIndicator/><SliderThumb/></SliderTrack></SliderControl><SliderValue/>
     </Slider><FieldDescription>Adjust the workspace density in steps of 10.</FieldDescription></Field>
     <div class="actions"><Button type="reset">Reset preferences</Button><Button type="submit" variant="primary">Save preferences</Button></div>
     <p id="preferences-result" class="status" role="status">{controlsNotice}</p>
    </form>
   </CardContent>
  </Card>
  <div class="sample-grid">
   <div class="stack sample-stack">
    <h3>Textarea</h3>
    <Field invalid><FieldLabel>Invalid description</FieldLabel><Textarea placeholder="Required"/><FieldError match>Enter a description.</FieldError></Field>
    <Field><FieldLabel>Read-only description</FieldLabel><Textarea defaultValue="Read only" readOnly/></Field>
    <Field disabled><FieldLabel>Disabled description</FieldLabel><Textarea defaultValue="Disabled"/></Field>
   </div>
   <div class="stack sample-stack">
    <h3>Radio Group / Switch</h3>
    <RadioGroup aria-label="Disabled choice" defaultValue="selected" disabled><label class="checkline"><Radio value="selected"/> Disabled selected</label><label class="checkline"><Radio value="other"/> Disabled unselected</label></RadioGroup>
    <label class="checkline"><Switch defaultChecked={false}/> Off</label>
    <label class="checkline"><Switch defaultChecked disabled/> Disabled on</label>
    <label class="checkline"><Switch disabled/> Disabled off</label>
    <h3>Slider</h3>
    <Slider defaultValue={70} disabled><SliderControl><SliderTrack><SliderIndicator/><SliderThumb aria-label="Disabled density"/></SliderTrack></SliderControl><SliderValue/></Slider>
   </div>
  </div>
 </section>
 <section class="navigation-samples" aria-labelledby="navigation-title">
  <h2 id="navigation-title">Navigation and overlays</h2>
  <Card>
   <CardHeader><h3>Workspace tools</h3><p class="ui-text-muted">Navigation, actions and contextual information.</p></CardHeader>
   <CardContent>
    <Tabs bind:value={navTab}>
     <TabsList aria-label="Workspace views"><TabsTab value="overview">Overview</TabsTab><TabsTab value="activity">Activity</TabsTab><TabsTab value="archive" disabled>Archive</TabsTab></TabsList>
     <TabsPanel value="overview"><p>Workspace overview: local settings and status.</p></TabsPanel>
     <TabsPanel value="activity"><p>Activity: recent changes and actions.</p></TabsPanel>
     <TabsPanel value="archive"><p>Archive is unavailable.</p></TabsPanel>
    </Tabs>
    <div class="nav-tools">
     <Menu presentation="popover">
      <MenuTrigger id="nav-menu">Actions</MenuTrigger>
      <MenuContent align="start" sideOffset={4}>
       <MenuItem onSelect={()=>{navAction='Refresh selected';}}>Refresh</MenuItem>
       <MenuItem onSelect={()=>{navTab='activity';navAction='Activity selected';}}>View activity</MenuItem>
       <MenuItem disabled>Archive workspace</MenuItem>
      </MenuContent>
     </Menu>
     <Popover presentation="popover">
      <PopoverTrigger id="nav-popover">Note</PopoverTrigger>
      <PopoverContent align="start" sideOffset={4}>
       <PopoverTitle>Workspace note</PopoverTitle><PopoverDescription>Edit a local note or choose a preset.</PopoverDescription>
       <div class="feedback-stack">
        <Field><FieldLabel>Note text</FieldLabel><Input bind:value={navNote}/></Field>
        <Menu presentation="popover"><MenuTrigger id="nav-nested-menu">Presets</MenuTrigger><MenuContent align="start" sideOffset={4}><MenuItem onSelect={()=>{navNote='Review pending';}}>Review pending</MenuItem><MenuItem onSelect={()=>{navNote='Ready';}}>Ready</MenuItem></MenuContent></Menu>
        <PopoverClose>Done</PopoverClose>
       </div>
      </PopoverContent>
     </Popover>
     <Tooltip type="description" delay={250}><TooltipTrigger id="nav-tooltip" onclick={()=>{navTab='overview';navAction='View reset';}}>Reset view</TooltipTrigger><TooltipContent sideOffset={4}>Return to the overview tab.</TooltipContent></Tooltip>
    </div>
    <p id="nav-action" class="status" role="status">{navAction}</p>
    <p class="ui-text-small">Note: {navNote}</p>
   </CardContent>
  </Card>
 </section>
</main>
<style>
 main { max-width:48rem; margin:var(--ui-space-8) auto; padding:0 var(--ui-space-4) var(--ui-space-8); }
 .mast { display:flex; justify-content:space-between; gap:var(--ui-space-2); border-bottom:var(--ui-border-width) solid var(--ui-border-control); padding-bottom:var(--ui-space-2); font:var(--ui-text-xs)/var(--ui-leading-xs) var(--ui-font-mono); color:var(--ui-text-muted); }
 h1 { margin:var(--ui-space-4) 0 var(--ui-space-1); } h2,h3 { margin:0; }
 .intro { margin:0 0 var(--ui-space-4); color:var(--ui-text-muted); }
 .panel { border:var(--ui-border-width) solid var(--ui-border-container); padding:var(--ui-space-4); }
 .stack { display:grid; gap:var(--ui-space-3); min-width:0; }
 .checkline { display:flex; align-items:center; gap:var(--ui-space-1); min-height:var(--ui-target-min); }
 .actions { display:flex; flex-wrap:wrap; justify-content:flex-end; gap:var(--ui-space-2); }
 .status { margin:0; color:var(--ui-text-muted); font-size:var(--ui-text-xs); }
 .dialog-row { display:flex; justify-content:flex-end; padding-top:var(--ui-space-3); margin-top:var(--ui-space-3); border-top:var(--ui-border-width) solid var(--ui-divider); }
 .samples { margin-top:var(--ui-space-6); }
 .sample-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr)); gap:var(--ui-space-6); padding-top:var(--ui-space-4); }
 .sample-stack { align-content:start; gap:var(--ui-space-2); }
 .buttons { display:flex; flex-wrap:wrap; align-items:flex-start; gap:var(--ui-space-2); }
 .information-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .info-status { display:flex; align-items:center; flex-wrap:wrap; gap:var(--ui-space-2); }
 .type-sample { display:grid; gap:var(--ui-space-2); }
 .type-sample > :where(p,ul) { margin:0; }
 .feedback-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .feedback-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,17rem),1fr)); gap:var(--ui-space-2); }
 .feedback-stack { display:grid; gap:var(--ui-space-2); min-width:0; }
 .progress-label { display:flex; align-items:baseline; justify-content:space-between; flex-wrap:wrap; gap:var(--ui-space-2); }
 .loading-slot { display:inline-flex; flex:none; }
 .loading-hidden { visibility:hidden; }
 .control-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 #preferences-result { overflow-wrap:anywhere; }
 .navigation-samples { display:grid; gap:var(--ui-space-3); margin-top:var(--ui-space-6); }
 .nav-tools { display:flex; align-items:flex-start; flex-wrap:wrap; gap:var(--ui-space-2); margin-block:var(--ui-space-3); }
</style>
